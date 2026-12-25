# Memory / RAG architecture

Reference for how embeddings are produced and where vectors are stored across the
fleet. Locked in 2026-07-22.

## The stack

| Layer | All platforms (Linux / Windows / macOS / FreeBSD / OpenBSD) |
|-------|-------------------------------------------------------------|
| Embeddings | llama.cpp (nomic GGUF Q8_0); fastembed opt-in via `EMBEDDING_LOCAL_BACKEND=fastembed` |
| Vector store | Qdrant (native package on the BSDs) |

Embeddings and the vector store are separate concerns. The embedding backend turns
text into vectors; Qdrant stores and searches them. The backend can differ per
platform without the store caring, which is what lets FreeBSD swap ONNX for GGUF
while everything downstream stays identical.

## Embedding layer

### Model: nomic-embed-text-v1.5 (Q8_0 GGUF on llama.cpp)

768-dim (truncated to 256, see below), roughly 130 MB at Q8_0, Apache-2.0.

Context note: nomic-v1.5 advertises an 8K context, but that relies on **Dynamic
NTK-Aware RoPE**, which llama.cpp doesn't implement, so every GGUF (nomic's own
included) reports `n_ctx_train=2048`, and there is no "properly converted" 8K GGUF to
find, from any quantizer. 8K is reachable only as a **load-time YaRN substitute**
(`n_ctx=8192`, `rope_scaling_type=yarn`, `rope_freq_scale=0.75`, nomic's documented
recipe). We default to 2048 (`LLAMACPP_EMBED_CTX`) because memory entries and RAG
chunks are far shorter; the naive `n_ctx=8192` without YaRN doesn't extend context,
it just runs inputs past the trained range and degrades them. Raise it with YaRN only
if RAG needs to embed genuinely long documents in one vector.

It replaces `all-MiniLM-L6-v2`, which had been the default. all-MiniLM is a 2021
model with a 384-dim output and a 256-token context; nomic gives meaningfully better
retrieval and a 32x larger context window at a comparable footprint, and it is
trained for the asymmetric query/document prefixing we now use.

qwen3-embedding was considered and rejected. It isn't fastembed-supported (it's
decoder-based, not BERT-style), it's 4-5x heavier (595M vs 137M params), and its
advantages (multilingual coverage, 32K context) don't buy anything for a
single-user English workspace.

### Backend selection

**llama.cpp (GGUF Q8_0) is the local default on every platform.** A configured HTTP
endpoint (`EMBEDDING_URL`) still wins when present; absent that,
`src/embeddings.py::build_local_embed_client()` builds `LlamaCppEmbedClient`, and
`src/embedding_lanes.py::_build_local_lane_client()` does the same for the lane.

The fleet used to split: fastembed (ONNX) on Linux/Windows/macOS, llama.cpp only on
the BSDs (onnxruntime has no BSD binding). We unified on llama.cpp because the split
bought nothing and cost maintenance:

- **Per-item latency, the actual hot path (every RAG query, memory search, and
  tool-selection embeds one item), is a wash:** ~6 ms fastembed vs ~7 ms llama.cpp
  Q8. Both imperceptible.
- fastembed's *only* real advantage is **bulk throughput** (~240 vs ~136 docs/s
  batched). But bulk only happens on a one-off full reindex, where even the slower
  backend finishes a few thousand memories in seconds; the memory workload
  otherwise embeds one item at a time.
- **Retrieval accuracy is quant- and backend-independent** on this task: on a
  30-doc / 12-query paraphrase set, fastembed INT8 and llama.cpp Q8 scored the
  *identical* top-1 0.917 / top-3 1.000 and agreed on 10/12 queries.

All three figures are reproducible on demand: run
`tooling/benchmark_embedding_backends.py` (it builds a topic-labelled corpus and
compares both backends on accuracy, per-item latency, and bulk throughput).
**Measure on an idle host:** these are CPU-bound with OpenMP threads, so a
competing load (e.g. a VM compiling in the background) inflates per-item latency by
100x and makes the comparison meaningless, a lesson learned the hard way here.
- One backend means one provisioning story (no onnxruntime wheel-hunting) and no
  cross-backend vector drift.

**Native build beats the wheel (and fastembed) on the hot path, and the win
is compiler-scoped: GCC/Clang yes, MSVC no.** The prebuilt wheels target a
generic AVX2 baseline; a native source build (`GGML_NATIVE`, `-march=native`)
uses the host's full SIMD (AVX-512 VNNI drives the Q8_0 dot-products).
Measurement protocol for every figure below (2026-07-23/24): **one VM running
at a time, host and guest independently verified idle, two consistent passes.**
Numbers taken under any weaker discipline were discarded and re-measured.

| Platform (12-vCPU VMs; Linux bare metal) | llama.cpp build | per-item p50 | bulk |
|---|---|---|---|
| Linux host (Zen 4) | native (GCC-class, AVX-512+VNNI+BF16) | 4.9 ms | ~207 docs/s |
| Windows | **Clang+Ninja native + OpenMP** (AVX-512+VNNI+BF16) | 5.3-5.5 ms | 175-187 docs/s |
| FreeBSD | native clang (AVX-512+VNNI+BF16) | 5.3-5.7 ms | 179-187 docs/s |
| macOS x86_64 | patched sdist, SIMD+AVX-512 on, BLAS off | 5.4-5.9 ms | 155-191 docs/s |
| OpenBSD | native clang (AVX-512+VNNI+BF16) | 7.0 ms | ~142 docs/s |

macOS provisioning is automated: `start-macos.sh` runs
`tooling/provision_macos_embeddings.py`: a no-op on Apple Silicon (current
wheels are optimal), the patched SIMD build on Intel (idempotent, verified
end-to-end on the bench: the script-produced build reproduces the hand-built
numbers, 5.7-5.9 ms). Metal stays ON for real Macs; `ODYSSEUS_MAC_NO_METAL=1`
covers Metal-less VMs. The Metal-ON path is untested on real hardware (no
physical Mac in the fleet), bounded by the fastembed fallback and the setup
verifier. Real-hardware expectations: Apple Silicon top tier out of the box,
Xeon-W Intel close to these numbers, Core-family Intel around 8 ms (AVX2, no
AVX-512).

**Reading the spread: a stack of priced taxes, not mystery variance.** Linux
leads solely because it is bare metal. Every VM pays a ~10-15% virtualization
tax (FreeBSD and Windows, with identical builds and SIMD, land at 5.3-5.7 vs
the host's 4.9; that delta IS the tax). macOS additionally pays whatever its
qemu CPU *feature mask* withholds: not instruction translation (execution is
native under KVM) but instructions the masked model never advertises; widening
the mask with AVX-512 flags was worth 2.5 ms. On real Apple hardware the tiers
are: Apple Silicon best (native arm64/NEON/Metal), Xeon-W Intel Macs near our
bench, Core-family Intel Macs (the majority) at the ~8 ms AVX2 tier. OpenBSD
pays a deliberate security tax on top of the VM tax (hardened malloc, measured
at 0.5-2.5 ms below, plus kernel mitigations), which is the price
of choosing OpenBSD and is accepted, not tuned away.

**Old-model A/B: two tiers, two jobs (2026-07-24).** The benchmark now runs
the replaced model, `all-MiniLM-L6-v2`, at its native 384 dims (its own
truncation bypassed, since chopping a non-Matryoshka model to 256 would sandbag
the baseline) alongside both nomic backends, on two corpora:

- *Topic corpus (easy tier)*: both models at ceiling. MiniLM top-1 1.000,
  nomic 0.917 (single miss at rank 2, top-3 1.000). A one-query delta on
  n=12 is noise; this tier proves the backend/quant choices don't degrade
  retrieval, nothing more. Do not cite it for model superiority.
- *Hard corpus (v2)*: memory-shaped content built to separate models, scored
  against one pooled 122-doc index (41 scored queries + 40 background filler
  memories, so every stored memory is a ranking distractor: a lived-in
  store, not a toy pool). Five sections: **trap** (15 polysemy pairs,
  python the pet vs Python the language, SSH keys vs house keys), **stale**
  (8 current-vs-outdated fact pairs), **numeric** (6 quantity-binding pairs),
  **relation** (6 whose-attribute-is-it pairs), **long** (6 consolidated
  notes at production chunk size with the fact past MiniLM's 256-token
  window). Results (deterministic per backend, `BENCH_HARD_VERBOSE=1` prints
  every miss):

  | model | trap | stale | numeric | relation | long | overall |
  |---|---|---|---|---|---|---|
  | nomic / fastembed INT8 | 13/15 | 3/8 | 6/6 | 6/6 | 5/6 | **0.805** |
  | nomic / llama.cpp Q8 | 11/15 | 3/8 | 6/6 | 6/6 | 5/6 | **0.756** |
  | all-MiniLM (old) | 11/15 | 4/8 | 6/6 | 6/6 | **1/6** | 0.683 |

  Three readings. (1) The long-doc column is the structural argument made
  concrete: a 256-token model cannot retrieve a fact it never embedded, and
  our production chunks are ~512 tokens. (2) The **stale section defeats
  every model roughly equally**: embedding similarity cannot rank "switched
  to green tea in June" above "drinks two cups of coffee every morning" for
  a "now" query. That is a measured argument that staleness is the memory
  layer's job (supersede/consolidate on write), not retrieval's. (3) The two
  nomic quants diverge slightly at the hard margin (a 2-item delta on n=41,
  within small-n noise; both remain above MiniLM), so the precise claim is
  "backend-equivalent within noise", not "backend-identical".

So the upgrade case is measured, not just argued: parity on easy retrieval,
separation on long-document recall and (with density) polysemy, plus prefix
training, 8K context, Matryoshka, and published MTEB scores. Known limits,
stated: single-author corpus, and section sizes (6-15 items) resolve large
effects only.

**Is 256-dim Matryoshka optimal? (dim sweep, `BENCH_DIM_SWEEP=1`.)** Same
768-dim embeddings truncated + renormalized at 64 through 768: top-1 is flat
at 0.917 from 64 through 512 (768 recovers the one missed query, noise-level
on n=12), while the mean top1-vs-top2 similarity margin peaks exactly at
256 (0.0738 vs 0.060 at 128 and 0.068-0.072 at 384-768). So 256 sits at the
decisiveness peak while cutting vector size and search cost 3x: a justified
operating point. The sweep was later repeated at 140-query resolution on
the full benchmark corpus with the same verdict: R@1 is a noise band
(0.793-0.821) from 128 through 768 dims, so widening past 256 buys nothing
measurable.

Reference points, same protocol: fastembed 5.8-6.1 ms / ~300-317 docs/s
(Linux/Windows); on macOS x86 fastembed measures 3.9 ms / ~310 docs/s vs
llama.cpp's 5.0 / ~140 (two passes, 2026-07-24); fastembed **wins per-item
there**; the generic wheel on Windows 7.0 ms / 140-145 (same slot as its
Clang rival). Accuracy is identical everywhere (top-1 0.917 / top-3 1.000).
So per-item, native llama.cpp meets or beats fastembed on Linux, Windows,
and FreeBSD; loses ~1 ms on macOS x86 and ~1 ms+ on OpenBSD; on the BSDs
fastembed is not an option at all (no onnxruntime builds, the reason this
migration exists). The unified default stays llama.cpp everywhere: one
provisioning story and aligned lane vectors are worth an imperceptible ~1 ms
on the two platforms where fastembed is faster, and fastembed remains an
opt-in (`EMBEDDING_LOCAL_BACKEND=fastembed`) where it runs. Bulk remains
fastembed's win (~2x) and only matters on one-off reindexes.

**End-to-end memory search (what a user actually feels).** The integration
verifier times `MemoryVectorStore.search()` through the live server: query
embed + one Qdrant HTTP query + adapter conversion. Fleet numbers, solo-VM
protocol, two passes each (e2e p50): Linux 9.2/9.5, FreeBSD 6.3/5.8,
macOS x86 7.3/7.2, Windows 9.7/10.5, OpenBSD 10.4/10.5 ms. Windows carries a
fat tail (p95 26-35 ms vs 16 or less elsewhere) present in both passes: loopback
TCP jitter plus Defender network inspection, tail-only. Decomposed on the
Linux host (n=30): query embed p50 5.9 ms + Qdrant HTTP query 1.6 ms +
~1 ms adapter accounts for the 8.7 ms search, so the store adds only ~2.5 ms and the
platform spread in e2e tracks the embedder, not Qdrant. It used to be ~15 ms: `search()` carried an
exact `count()` guard plus two `lane.count()` pre-checks per lane, each an
HTTP round-trip in server mode (free under the old embedded store, which is
how they went unnoticed). Qdrant returns fewer or zero hits when `limit`
exceeds the stored points, so the guards defended nothing and were removed;
`tests/test_embedding_lanes_memory.py` now asserts search performs zero
`count()` calls. The same change fixed `search()` embedding queries without
the `search_query:` prefix nomic is trained on (the RAG path via
`query_lanes()` already had it).

**Server vs embedded, measured (`tooling/benchmark_memory_store.py`).** One
process, n=100, host, two passes each: server mode search e2e p50 6.1/6.4 ms
(embed 4.9 + HTTP query 1.0 + ~0.4 adapter), `add()` p50 9.4/9.6 ms;
embedded mode e2e 5.3/5.4 ms (in-process query 0.1 ms). **The managed-server
tax is ~0.9 ms per search and ~1-2 ms per add**: the price of multi-process
concurrency, which the embedded store cannot provide at any price (exclusive
storage lock, single writer, by design; there is no shared-file mode, and
routing consumers through one owning process over IPC is just a worse
hand-rolled server). Decision: managed server stays the default.

**Multi-process contention was a real, hidden collapse, now fixed.** The
benchmark's 4-process probe (workers barrier-synchronized past model load,
so it measures steady state) initially showed search p50 of ~3.6 s. Isolated
to pure embedding: llama.cpp selects `n_threads_batch` for any multi-*token*
call (i.e. every query), and that pool defaulted to all cores, so each
process spun an all-cores OpenMP team (2 procs on the 24-core host: 4.9 ms to
1.3 s per embed, a 260x collapse; app + memory MCP is exactly this 2-process
topology). `n_threads_batch` now defaults to `min(8, cpu)`: single-item
unchanged (5.0 vs 4.9 ms), bulk down 15% (override
`LLAMACPP_EMBED_THREADS_BATCH` for a one-off reindex), and 4-process
contention degrades gracefully (search p50 19-29 ms, ~55-65 searches/s
aggregate) instead of collapsing. Cross-platform 2-proc spot-checks (12-vCPU
VMs, solo protocol, capped vs uncapped): FreeBSD 6.3/6.6 vs 17-25 ms (libomp,
milder at lower core count); Windows 9.7/10.6 vs 11.7/13.8 ms (LLVM libomp
spins least, mildest case); OpenBSD is the pathological one: its build has
no OpenMP, and ggml's own spin threadpool livelocks the scheduler when 2x8
threads oversubscribe 12 vCPUs, giving deterministic ~35 s stalls per embed;
at 2x4 it runs a clean 13 ms. OpenBSD therefore caps at `min(4, cpu)`
(costs ~4 ms solo, 7.5 to 11.7 ms; verified live post-deploy at 13.0/13.1 ms
2-proc). Windows re-measured post-cap: llama.cpp 4.9 ms / fastembed 4.6,
per-item parity within day-to-day noise there, superseding the earlier
"llama.cpp ahead on Windows" reading. Benchmark hygiene encoded in the tool: it
refuses to run if the store already holds vectors (a leftover server on the
port silently turns `add()` into duplicate-skips and fakes sub-ms writes).

**OpenBSD's residual gap is a deliberate security tax, measured and accepted.**
An A/B/B/A/B/A alternation showed default hardened malloc at 7.0-9.4 ms
(state-dependent) vs a rock-stable 6.9 ms with `MALLOC_OPTIONS=jfu` (junking,
freecheck, and free-unmap disabled); bulk is unaffected. **We do not deploy
the relaxation**: weakened malloc hardening is antithetical to running OpenBSD
in the first place. The measurement stands as the explanation of the gap, not
as an option. Kernel mitigations account for the remainder.

Windows specifics, the deployed config and two dead ends:
- **Clang+Ninja native with OpenMP: 5.3-5.5 ms / 175-187 docs/s.** LLVM 19 +
  `pip install ninja`, then `CC/CXX=clang(.exe)`, `RC=llvm-rc.exe`,
  `--config-settings=cmake.args=-GNinja;-DGGML_OPENMP=ON` plus explicit
  `OpenMP_*` cache entries pointing at LLVM's libomp (find_package won't find
  it alone), and **copy `libomp.dll` next to `llama.dll`** or the module fails
  to load. OpenMP alone was worth ~1 ms (6.2-6.4 without it). (Upstream's own
  build docs recommend Clang on Windows.) MAX_PATH: the sdist needs
  `LongPathsEnabled=1` + a short `TMP` to even extract. Defender: exclude the
  project dir on benches or every rebuild eats a 10-minute scan tax.
- MSVC: `GGML_NATIVE` is a no-op (no `-march=native`); plain build matches the wheel, and
  explicit `GGML_AVX512[_VNNI/_VBMI]` *regressed* to 9.9-10.3 ms: MSVC's
  AVX-512 codegen pessimizes these kernels (`GGML_AVX512_BF16` doesn't compile
  at all: `error C2440` in llamafile sgemm). Don't build with MSVC.
- Generic wheel: fine fallback where installing LLVM isn't wanted.

The BSDs are always source builds (no BSD wheels exist). Two provisioning traps
fixed in `tooling/provision_bsd_memory.sh`: build with `--no-build-isolation`
(pip's isolated build env pulls cmake/ninja from PyPI, which have no BSD
wheels; use pkg cmake/ninja + venv scikit-build-core), and never pass
`GGML_NATIVE=OFF` (the leftover that once cost OpenBSD 30%). On Linux the wheel
remains the install default (no toolchain requirement); upgrade a capable
GCC/Clang host with:

```sh
venv/bin/pip install --no-cache-dir --no-binary llama-cpp-python \
    --force-reinstall --no-deps "llama-cpp-python==<pinned version>"
```

Batching note (measured, and enforced by an abort in llama.cpp): encoder models
require the whole batch to fit one `n_ubatch`, and raising `n_batch`/`n_ubatch`
above 512 *reduces* bulk throughput; 512/512 is the optimum, and there is no knob
to close the bulk gap. For a genuinely large one-off reindex where bulk rate
matters, `EMBEDDING_LOCAL_BACKEND=fastembed` remains available where
onnxruntime exists.

**Intel-mac ceiling (x86_64 macOS).** Three upstream llama-cpp-python packaging
facts cap this platform, none of them ours to fix in config:

1. The prebuilt wheel index stops at **0.3.2** for x86_64 macOS (abetlen stopped
   building Intel-mac wheels), and that 0.3.2 wheel SIGSEGVs inside `ggml.dylib`
   on model load (confirmed by macOS crash report). The wheel path is a dead end;
   Intel macs must **source-build** the pinned version.
2. The project's own `CMakeLists.txt` **force-sets `GGML_METAL ON`** for all
   Apple builds (`CACHE BOOL ... FORCE`), so `CMAKE_ARGS`, `SKBUILD_CMAKE_ARGS`,
   and `--config-settings=cmake.args` are all silently overridden. On a machine
   without a usable Metal device (e.g. a VM), `llama_context` creation hard-fails
   (`ggml_metal_init: failed to create command queue`) instead of falling back to
   CPU. The only fix is patching the sdist's `CMakeLists.txt` to set it OFF
   before `pip install`. (The app degrades gracefully meanwhile:
   `build_local_embed_client()` falls through to fastembed.)
3. The same Apple block **force-disables AVX, AVX2, FMA, and F16C** on x86_64,
   but these are ordinary (non-FORCE-immune in the sdist patch sense) lines, so
   the same sdist patch that fixes Metal also turns them back on. The deployed
   Intel-mac build has SIMD enabled.
4. **Disable Accelerate/BLAS too** (`-DGGML_ACCELERATE=OFF -DGGML_BLAS=OFF`).
   ggml routes batched matmuls through BLAS by dequantizing Q8 to f32 first;
   measured on the bench, the Accelerate build ran 8.5 ms / 100 docs/s vs
   8.1 ms / 130 with BLAS off; Accelerate cost 30% of bulk throughput for a
   quantized model.

Bench-VM notes: the macOS VM is **not** host-passthrough despite its libvirt
`<cpu>` element claiming so: a `qemu:commandline` `-cpu Haswell-noTSX,...`
override wins. Appending `+avx512f,+avx512dq,+avx512bw,+avx512vl,+avx512vbmi,
+avx512vnni` to that line boots fine, macOS enables the AVX-512 XSAVE state
(verified by a real embed, no SIGILL; macOS shipped AVX-512 Xeon-W hardware),
and the resulting VNNI build took the bench from 8.1 ms / 130 to
**5.4-5.9 ms / 183-191**. Caveat for real deployments: most Intel Macs are
Core-family with no AVX-512 (only iMac Pro / Mac Pro Xeon-W have it), so
expect the AVX2 tier (~8 ms) on typical Intel-Mac hardware. Apple-silicon
Macs are unaffected by all of this (arm64 wheels are current, Metal exists,
NEON is on).

**Odysseus is already a llama.cpp/GGUF-native app; embeddings were the lone
exception.** Local LLM inference already runs through `llama-server` as a first-class
backend; the codebase carries dedicated integration for its slot-affinity hints
(issue #2927), its `/props` discovery endpoint, its `timings` block, and its
`--jinja` handling. GGUF is a format the project already ships and reasons about.
fastembed was the *one* feature dragging in a whole **second** native ML stack
(onnxruntime, the ONNX model format, and their own tokenizer/stemmer
dependencies) purely to embed. Unifying on llama.cpp means one local-ML engine and one model format
end to end. (The binding added here, `llama-cpp-python`, is a distinct pip artifact
from the `llama-server` binary the app talks to over HTTP: same engine, same GGUF
format, same platform knowledge, different interface. Serving embeddings from a
`llama-server` `/v1/embeddings` endpoint via the existing `EMBEDDING_URL` path is the
even-tighter option for anyone who'd rather run a server than load the model
in-process.)

**The onnxruntime baggage that evaporates.** Everything below existed *only* to keep
fastembed/onnxruntime working, and is now dead weight the fork sheds:
grep-verified, 14 workaround sites across the tree.

- The Windows **MSVC Redistributable** requirement: onnxruntime's `.pyd` links the
  MSVC runtime; without it the DLL load fails (`setup.ps1` installs it; the verifier
  special-cases the error).
- **~30 lines of broken-symlink cache-healing** in `FastEmbedClient`: the HF-hub
  cache stores the model as symlinks that Windows on a UNC/network share refuses to
  follow (`WinError 1463`), silently degrading semantic memory; the code detects the
  dead link and forces a re-download.
- The module-top **`HF_HUB_DISABLE_SYMLINKS`** env hack, set before any import so
  onnxruntime can load the model at all on Windows.
- On the BSDs, fastembed's **`py-rust-stemmers`** dependency has no wheel and needs
  the Rust toolchain to compile; onnxruntime has no BSD build at all.
- **Arch-mismatch onnxruntime wheels** (`setup.py` guards against pip pulling the
  wrong-CPU binary).
- The **fastembed to llama.cpp fallback branching** itself: a two-backend selection
  path in `embedding_lanes.py` and the verifier, now a single default with an opt-in.

**What it opens up (the future the fork gains).** fastembed can only run models in its
**curated ONNX registry**; llama.cpp runs **any GGUF**, so the whole community
embedding-model ecosystem becomes reachable by changing an env var:

- **Model upgrades are one line.** The multilingual path documented below
  (`nomic-embed-text-v2-moe`, `bge-m3`, `arctic-embed-v2`) is `LLAMACPP_EMBED_REPO` /
  `LLAMACPP_EMBED_FILE`, no code change, which is impossible on fastembed unless they happen
  to have ONNX-converted that model.
- **Quant is a choice, not a given.** f16 / Q8 / Q6 / Q4 per the RAM-vs-quality
  tradeoff, instead of whatever single quant fastembed shipped.
- **The community quantizer ecosystem is in reach** (bartowski, mradermacher, and
  the rest): the same library the fork's GGUF-discovery work already taps for LLMs
  now applies to embedders too.
- **True 8K context** via the load-time YaRN path (see the model note above), a
  llama.cpp runtime lever fastembed doesn't expose.

`LlamaCppEmbedClient` runs nomic-embed-text-v1.5 as a Q8_0 GGUF via
`llama-cpp-python`, mean pooling + L2 normalization, with two thread configs:
`n_threads` (default min(4, cores)) drives the per-item hot path (single-item
latency is flat past ~4 threads) while `n_threads_batch` (default all cores) drives
the rare bulk reindex. fastembed stays reachable for a one-off via
`EMBEDDING_LOCAL_BACKEND=fastembed`. Both expose the same
`encode(texts, normalize_embeddings) -> (N, dim)` signature and apply the same nomic
prefixes + Matryoshka truncation, so vectors line up regardless of backend.

### Why in-process, not an app-managed llama-server (decided, don't re-litigate)

The default local backend loads the GGUF **in-process** via `llama-cpp-python`, rather
than the app spawning and lifecycle-managing a `llama-server` to embed against over
HTTP. The decision rule is *does centralizing solve a correctness or heavy-resource
problem worth a server lifecycle?*, and embeddings trigger neither:

- **Qdrant is a server** because it holds shared *mutable state* behind a single-writer
  lock (the app and the memory MCP subprocess collide on the embedded store), a
  correctness requirement.
- **The LLM is a server** because the generation model is a *heavy shared resource*
  (large, often GPU-resident, loaded once and shared).
- **Embeddings are neither**: a stateless pure function (text to vector, no lock, each
  process can hold its own copy) over a small CPU model (~130 MB). Centralizing buys
  nothing you'd pay lifecycle cost for, and an always-on embedding server would
  re-introduce exactly the port/orphan/shutdown handling `qdrant_server.py` already
  carries, plus a localhost round-trip per ~7 ms embed.

Anyone who *does* want to serve embeddings (out-of-process isolation, a shared
llama-server on a multi-client host) already can: set `EMBEDDING_URL` to any
OpenAI-compatible endpoint (including their own `llama-server` `/v1/embeddings`) and
it takes precedence over the in-process backend. So both options exist; only the simple
one is maintained.

### If multilingual retrieval is ever needed: upgrade the model

The whole analysis above assumes an **English (or English-dominant) workspace**,
where nomic-embed-text-v1.5 is the right call: small, fast, and retrieval quality
that a bigger model won't measurably beat on English memory/RAG. That assumption is
the hinge. If memories or RAG documents are stored and searched in **other
languages**, v1.5 is the wrong tool (it's English-centric) and the fix is a *model*
upgrade, not a quant or context tweak.

Recommended multilingual upgrade: **`nomic-ai/nomic-embed-text-v2-moe`**. It is the
best *fit* for this architecture, not just a leaderboard name:

- Leading multilingual retrieval (~100 languages) at its size class, competitive
  with models twice its size, which is exactly the axis v1.5 is weak on.
- Same nomic family: same `search_query:` / `search_document:` prefixes and Matryoshka
  768-to-256, so it slots into the existing prefix + 256-dim pipeline with **no lane or
  code change**, only the `LLAMACPP_EMBED_REPO` / `LLAMACPP_EMBED_FILE` env vars
  (point them at `nomic-ai/nomic-embed-text-v2-moe-GGUF`).
- Merged llama.cpp support ([ggml-org/llama.cpp#12466](https://github.com/ggml-org/llama.cpp/pull/12466)),
  official GGUF, HF-parity to ~6e-7 MSE, so it runs in the same unified llama.cpp
  path on every platform.

Cost of the upgrade, to weigh consciously: ~305M MoE params vs v1.5's ~137M, higher
RAM (MoE keeps all experts resident) and somewhat slower per-item embeds. Switching
backend/model changes the lane fingerprint, triggering a one-time reindex from the
canonical memory store (automatic; see Lifecycle). **Only take this on if
multilingual is a real requirement**; on English it's a lateral move at higher cost.

Alternative if maximum multilingual quality matters more than fit: `BAAI/bge-m3`
(strong multilingual, native 8192 context), but it's larger, fixed 1024-dim (a lane
dimension change, not a drop-in), and uses different prefixing. Prefer v2-moe unless
a benchmark on your actual multilingual data justifies the heavier switch.

Whichever is chosen, decide it with a retrieval benchmark on **multilingual** pairs
(where the gain actually shows), not English; on English our own benchmark is flat
across models and would hide the difference.

### Optional GPU offload for the embedder (vendor-neutral)

`ODYSSEUS_EMBED_GPU_LAYERS` (default 0) offloads the llama.cpp embedder to
a GPU; `ODYSSEUS_EMBED_GPU_DEVICE` picks the Vulkan device index on
multi-GPU machines (CUDA builds use CUDA_VISIBLE_DEVICES instead). The
default changes nothing anywhere: a CPU-only llama-cpp-python build
ignores the flag entirely.

Why this exists, measured (placement study in the author's Biscuit
benchmark suite, 2026-07-25; the suite is separate from this repo and
not yet published, so the figures that matter are reproduced here): on the
smallest iGPU AMD ships (2 CUs), embedding throughput under a fully
saturated CPU is 42-43 docs/s where CPU-only embedding collapses to
0.6-1.5 - at least a 28x advantage (the verified-idle rerun measured
~70x), with paired-test score neutrality (1-0 discordant
queries vs CPU kernels). The architecture point is resource negotiation:
the LLM owns the discrete GPU, the app owns the CPU, and the iGPU is the
one device nothing else contends for, over unified memory. On 780M-class
APU mini-PCs the same path plausibly wins outright even solo.

Vendor-neutral by construction: n_gpu_layers is honored by every
llama.cpp GPU backend, and the Vulkan backend covers AMD (RADV), Intel
(ANV/Arc), and NVIDIA without any vendor toolkit. Requires a
llama-cpp-python built with GGML_VULKAN (or CUDA/Metal); who should turn
it on: multi-GPU or APU machines where the CPU is busy - which is every
machine actually running a local assistant.

`tooling/provision_vulkan_embeddings.py` builds that Vulkan-enabled
llama-cpp-python into the active venv (idempotent, `--check` to probe,
prerequisites reported with package hints, nothing privileged). Measured
safety property: a Vulkan build on a host with no usable Vulkan driver
enumerates zero devices and keeps the CPU path fully working, so
provisioning it can never regress a machine.

Verified live on the production client: gpu_layers=99, device 1 (RADV
iGPU), 18.4 ms query p50 with correct 256-dim output, matching the
study's independent measurement.

### Cross-platform vector compatibility

fastembed (INT8 ONNX) and llama.cpp (Q8 GGUF) are different quantizations of the
same nomic weights, so their vectors are about 0.96 cosine-compatible rather than
bit-identical. Each machine is self-consistent; the small drift only matters if
memory is ever synced across two machines running different backends, which the
current design doesn't do.

## Write-time supersede and hybrid recall

### The stale-fact problem is architectural, not a model choice

The stale section of the author's memory retrieval benchmark (an updated
fact coexists with its outdated predecessor; the query asks for the
current state) fails for all 18 embedding models tested: best 0.67, most
below 0.55. No embedding model
ranks "switched to green tea in June" above "drinks two cups of coffee every
morning" reliably, because both are excellent semantic matches for the query.
The fix has to happen at write time: when a fact is updated, its predecessor
must stop competing in search at all.

### Why supersede is two-tier, not automatic (measured)

Doc-doc cosine with the production embedder (nomic Q8_0, search_document
prefix both sides) was measured on the benchmark's labeled pairs
(2026-07-25; the probe lives in the benchmark suite, which is not yet
published, so the distributions the thresholds rest on are reproduced in
full in `src/memory_supersede.py` and below):

| pair class | n | min | median | max |
|---|---|---|---|---|
| true supersede (new fact vs its outdated predecessor) | 24 | 0.698 | 0.768 | 0.880 |
| trap (similar wording, both facts must survive) | 30 | 0.583 | 0.690 | 0.754 |
| cross (unrelated fact pairs) | 552 | 0.468 | 0.613 | 0.760 |

| threshold | supersede recall | trap false-positive | cross false-positive |
|---|---|---|---|
| 0.70 | 0.96 | 0.400 | 0.049 |
| 0.80 | 0.33 | 0.000 | 0.000 |

The distributions overlap: no threshold gives both useful recall and a safe
false-positive rate, and a false positive silently hides a real memory. So:

* **AUTO tier (>= 0.80, zero measured FP):** applied silently on write.
  Catches restatements and direct updates. The old entry keeps its JSON
  record (`superseded_by`, `superseded_at`; history is never destroyed) but
  leaves the vector index and every recall path.
* **SUGGEST tier (0.70-0.80):** candidates are returned to the writer: the
  agent tool result, the MCP response, the `/api/memory/add` response. The
  writer is the one party that knows "user switched to green tea" replaces
  the coffee fact; it confirms via the `supersede` action (tool/MCP) or
  `POST /api/memory/{new_id}/supersede` (API).

The auto-extraction pipeline got the same treatment, fixing a worse bug: it
used to DROP any extracted fact >= 0.72 similar to an existing one as a
"duplicate", and true updates have median similarity 0.768, so roughly half
of real corrections were discarded while the stale fact lived on. Now >= 0.80
stores the new wording and retires the old entry; 0.72-0.80 still drops (by
similarity alone, update vs duplicate is unknowable there; the marked
upgrade path is an LLM arbitration step in the extraction pipeline).

What this buys, measured at the system level (benchmark system-mode
study, 2026-07-25): on the stale section the raw model scores 0.500; the
AUTO tier alone lifts it to 0.583; with suggest-tier supersedes confirmed
it reaches 0.708 (5-0 discordant queries), a score no embedding model in
the 18-model matrix reached on stale, because the fix removes the stale
competitor instead of trying to out-rank it. The residual misses with
every stale decoy gone are ordinary retrieval difficulty, not staleness.

Thresholds are model-specific (env-tunable via
`ODYSSEUS_MEMORY_SUPERSEDE_AUTO`/`_SUGGEST`; `ODYSSEUS_MEMORY_SUPERSEDE=0`
disables): re-run the threshold probe if the embedding model changes.

### Hybrid recall: one implementation for every path

`src/memory_ranking.py` provides shared Okapi BM25 + dense fusion (weights
0.55 dense / 0.40 lexical / 0.05 recency-tiebreak, the chat path's
live-tested values). Before it, the chat path hand-rolled a binary-tf BM25
while the agent recall tool, the MCP server, and the memory API used a
keyword-category heuristic or vector-only ranking: three different answers
for the same query. Now recall, MCP search, API search, and the manage_memory
search action all rank through the shared fusion; the chat hot path keeps its
own tokenizer and category boosts (live-tested) but shares the fusion shape
and the superseded filter.

Status of the lexical term, corrected 2026-12-25: it lowers recall on the
memory benchmark. These weights, run through this module over 700 queries,
score R@1 0.464 against 0.584 for dense similarity alone with nomic at 256
dimensions (32-116 on the queries that differ, p = 4e-12), and 0.470 against
0.550 with all-MiniLM-L6-v2. R@5 falls too, 0.739 against 0.810 and 0.703
against 0.754. The cause is the normalization: the best BM25 match gets the
full 0.40 however weak it is. The benchmark has almost no rare identifiers,
so the case the term was added for is still unmeasured. The "confirmed" lift
recorded here in July (16-3, p = 0.0044) is withdrawn: it counted the same
140 queries five times. Record: `results/hybrid-dense.md` in the benchmark.

Two related negatives from July stand: widening the Matryoshka
truncation past 256 dims buys nothing (R@1 flat 128-768 at 140-query
resolution), and stock cross-encoder rerankers HURT memory-shaped
retrieval (bge-reranker-base 11-30 against dense order, p = 0.004); the
rerank headroom is real (recall@10 0.971) but harvesting it needs a
domain-tuned reranker, not a stock one.

Also fixed while wiring: the agent edit path re-embeds now
(`MemoryVectorStore.update`): `add()` skips already-indexed ids, so an
edited memory used to keep ranking by its old text forever.

## Vector-store layer: Qdrant (replacing ChromaDB)

### Why the change

The migration started from a concrete need: a vector store that runs on FreeBSD.
ChromaDB does not. Its server is a Python package whose default embedder is
onnxruntime-based, and onnxruntime has no FreeBSD Python binding, the same wall
fastembed hits. There is no native FreeBSD deployment path for it.

Investigating the FreeBSD requirement surfaced the answer from prior work rather
than a fresh search: the local-embedding + Qdrant stack from the private Qwen Code
fork (`megalonyx-monorepo`) fits Odysseus just as well. Qdrant is a single Rust
binary (no Python server, no onnxruntime, no Docker) and FreeBSD packages it
directly (`qdrant` server plus `py312-qdrant-client`), so it runs natively where
Chroma cannot. `qdrant-client` is a thin pure-Python client, and fastembed is
Qdrant's own embedding library, so the embed-and-store pairing is vendor-matched.

Recognizing those components pointed to a fleet-wide upgrade rather than a
FreeBSD-only patch: adopt the same store everywhere, including the pattern of
starting and stopping the store binary alongside the app on every platform. That
start/stop lifecycle is carried over from the Qwen fork, where it was already
built; it is not inherited from this repo's `start-macos.sh`.

### Prior art

The Qwen Code fork (`megalonyx-monorepo`) already runs this stack: Qdrant as the
memory store with local and cloud tiers, cosine search, and a write-ahead log with
replay-on-startup recovery, all against a local Qdrant instance driven by
`QdrantClient`, plus the start/stop-with-the-app lifecycle. That project is where
the single-binary local-Qdrant approach, and its lifecycle mechanics, were proven
in use, which is why the FreeBSD investigation landed on it directly. The one
deliberate difference: megalonyx used all-MiniLM locally (384-dim) with a remote
Gemini model for its cloud tier; Odysseus is local-only and standardizes on nomic,
since remote embedding is off the table here.

### Lifecycle

The default is an **app-managed Qdrant server** (`src/qdrant_server.py`, launched
lazily by `get_vector_client()` in `src/vector_client.py`). The app resolves a
`qdrant` binary (PATH first, which covers the FreeBSD pkg and the OpenBSD source
build; then `BinManager` on Linux/macOS/Windows), starts it on `127.0.0.1:6333`
with storage under `DATA_DIR/qdrant`, and waits on `/readyz`. `ensure_running()`
is idempotent across processes: if something already answers on the port, it just
connects. The memory MCP subprocess therefore attaches to the server the app
started instead of launching a rival, and only the process that spawned the child
stops it.

Setting `QDRANT_HOST` (with optional `QDRANT_PORT`, default 6333) skips the
managed launch and connects to an external Qdrant, the path for a shared or
remote instance. `QDRANT_EMBEDDED=1` forces the embedded store for deliberate
single-process deployments and tests.

**Fallback: embedded local mode.** Where no server binary resolves (e.g. OpenBSD
without the source build), the client falls back to
`QdrantClient(path=DATA_DIR/qdrant)`, the in-process single-writer store. Its
*exclusive cross-process* lock is why server mode is the default: the app process
and the memory MCP subprocess both build a `MemoryVectorStore`, and under the
embedded store the lock's loser silently degrades to keyword memory
(`MemoryVectorStore.healthy`), leaving one of {UI memory routes, LLM memory tools}
without vector search, nondeterministically. Under server mode both processes
share the one server. Phase C of `tooling/verify_memory_integration.py` proves
this directly: a second OS process writes and searches the same collection while
the first client is open. On a crash the embedded lock is released with the
process (verified: a SIGKILLed holder does not block the next start).

Qdrant has no free-form collection metadata, so the per-lane embedding
*fingerprint* (which detects a model/dimension/endpoint change and triggers a
collection rebuild) is tracked in a local sidecar, `vector_fingerprints.json`
under the data dir, rather than on the collection.

## Optimized-nomic configuration

nomic is run for what it is, not as a drop-in all-MiniLM. Three settings, all
implemented alongside the Qdrant migration:

**Matryoshka truncation to 256-dim.** nomic-v1.5 is trained so the leading
dimensions carry the most signal, so both backends keep the first 256 of the 768
output dimensions and re-normalize. That's a 3x cut in vector size and search cost
for roughly a 1-2% retrieval hit. Qdrant collections are created at 256-dim.
`EMBEDDING_TRUNCATE_DIM` (default 256) tunes it.

**Asymmetric query/document prefixes.** Queries get `search_query:`, stored
documents get `search_document:`, applied at the two encode call sites that already
distinguish the two. nomic is trained on exactly this split, and it measurably
sharpens retrieval. Both backends apply the prefixes identically so vectors stay
aligned across platforms.

**Chunk size tuned to nomic, not maxed to its context.** The old `CHUNK_SIZE = 1000`
chars (about 250 tokens, in `src/personal_docs.py` and `src/rag_vector.py`) was a
leftover from all-MiniLM's 256-token limit. It's now 2048 chars, roughly 512 tokens,
with 300 chars of overlap. The point is deliberately *not* to fill the model's
context per chunk: a large chunk averages many sentences into one vector and dilutes
what the vector points at, so retrieval gets worse, not better. ~512 tokens is the
sweet spot between capturing enough context and keeping each vector about one idea.

## Status

Done and validated:

- nomic (Q8_0 GGUF on llama.cpp) is the default embedder on every platform;
  fastembed is opt-in via `EMBEDDING_LOCAL_BACKEND=fastembed`.
- Per-item latency reproduced on an idle host (`tooling/benchmark_embedding_backends.py`):
  ~6 ms fastembed / ~7 ms llama.cpp Q8: a wash, both imperceptible, which is what
  justifies dropping the fastembed split. Identical accuracy (top-1 0.917 / top-3
  1.000, 10/12 agreement). (Benchmark under load and the CPU-bound OpenMP path
  inflates llama.cpp ~100x; the tool now refuses to run at load >2 unless forced.)
- The install-time verifier recognizes both backends.
- **The app-managed Qdrant server is the default** (see Lifecycle), with the
  embedded single-writer store only as a fallback where no binary resolves.
  Full-stack integration is verified by `tooling/verify_memory_integration.py`
  (server-mode assertion, real llama.cpp write/search, concurrent second-process
  access, restart persistence): green on the Linux host, OpenBSD, and FreeBSD
  (2026-07-23; see `docs/fork/runbooks/openbsd-qdrant-build.md`). The FreeBSD run
  caught a real launch bug: the pkg's qdrant bakes /var/db/qdrant into its
  snapshots path and panicked as an ordinary user, silently dropping the app to
  the embedded store, fixed by pinning the snapshots path (and the gRPC port)
  in `src/qdrant_server.py`. Per-platform embedding numbers live in the
  Backend-selection table above (final, solo-VM protocol). **All five platforms
  passed the four-phase integration verifier** (Linux, OpenBSD, FreeBSD,
  macOS x86_64, Windows; the Windows pass re-run on its deployed Clang
  build), llama.cpp asserted as the live backend on each.
  Measurement lessons paid for during this work, kept so they aren't re-bought:
  Windows latency needs `perf_counter` (`monotonic()` ticks at ~15.6 ms there
  and read sub-tick embeds as 0.0); benchmarks are valid only with ONE VM
  running on the host and both host and guest verified idle (cross-VM qemu
  load silently inflated several early figures); Windows post-install churn
  (Defender + mscorsvw + SearchIndexer after a Build Tools install) fakes a
  regression for ~10 minutes, and macOS does the same via XProtectRemediator +
  trustd scanning freshly installed native binaries; gate on the scanner
  process being gone, not just CPU%; a macOS guest burning ~1.7 cores decoding an
  animated aerial wallpaper polluted every early macOS number (static
  wallpaper now set); wrong-cause history: OpenBSD's early 9.2 ms was blamed
  on platform hardening but was our provisioning script's `GGML_NATIVE=OFF`,
  and FreeBSD's early 11.9 ms was its 4-vCPU allocation, since raised to 12.
- Optimized nomic: 256-dim Matryoshka truncation, query/document prefixes, and the
  2048-char chunk size, applied identically by both backends. Validated
  on the host: 256-dim output, prefixes active (query vs document cosine 0.827), and
  sharper retrieval (best match 0.931 against the earlier 0.52).
- `qdrant-client` added as a dependency.
- The Chroma-to-Qdrant store swap. `src/vector_client.py` is a
  Chroma-shaped adapter over `QdrantClient`; the six Chroma call sites moved onto
  it and ChromaDB was removed outright (no data to migrate; nothing persisted).
  The adapter converts Qdrant's similarity score back to a Chroma-style cosine
  distance, maps arbitrary string IDs to UUIDs, and translates `where=` equality
  filters. Validated against a live Qdrant 1.18.3 with real nomic (256-dim):
  MemoryVectorStore (semantic recall ranks correctly; add/remove/rebuild) and
  VectorRAG (owner-filter isolation, hybrid ranking, delete-by-source).

### OpenBSD memory stack (self-contained, no onnxruntime, no grpcio)

OpenBSD reaches the same local stack as FreeBSD, but two PyPI deps have no OpenBSD
path and need explicit provisioning (`tooling/provision_bsd_memory.sh`, called by
`setup.sh`; idempotent):

- **Embedding: llama.cpp GGUF, built from source.** onnxruntime has no BSD build,
  so fastembed can't run; `llama-cpp-python` compiles cleanly (`GGML_NATIVE=OFF`).
  Two OpenBSD-only fix-ups after the build: its loader's platform allowlist names
  linux/freebsd but not openbsd (openbsd loads `.so` the same way), and OpenBSD's
  linker leaves the shared libs versioned (`libX.so.N`) without the unversioned
  `libX.so` symlink the ctypes loader expects. The nomic GGUF is fetched from
  HuggingFace on first run (`huggingface-hub`, installed without its Rust `hf-xet`
  accelerator, which also won't build).
- **Vector client: grpc import stub.** `qdrant-client` hard-imports `grpc`, and
  grpcio has no OpenBSD wheel (its bundled `upb` fails to compile; a system-libs
  build clears the LibreSSL wall but still dies on `upb`). Local mode never speaks
  gRPC at runtime, so a vendored import-only stub (`tooling/bsd/grpc_stub`) is
  installed only when real grpcio is absent. The llama.cpp OpenBSD loader fix is
  also a legitimate upstream contribution to `llama-cpp-python` (it already
  supports FreeBSD).

Still pending:

- **Single-writer under the embedded fallback (see Lifecycle).** RESOLVED in the
  default configuration: the app-managed Qdrant server lets the app process and
  the memory MCP subprocess share one concurrent store (verified end to end by
  `tooling/verify_memory_integration.py`, including on OpenBSD via the source
  build). The contention now exists only where the embedded fallback is actually
  in use: a host with no resolvable server binary. For that residual case the
  single-owner/proxy design (the MCP server routing vector ops through the app's
  memory API) remains the candidate fix. Tracked under its own issue and branch
  (#161).
