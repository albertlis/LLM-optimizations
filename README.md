# ⚡ LLM & HYBRID-MoE INFERENCE OPTIMIZATION PLAYBOOK (AI AGENT CONTEXT)
> **Engine:** RustingStrata (RS) 1.6.1 only.
> **Status tags:** `[ZMIERZONE]` measured in RS 1.6.1 (method page in `docs/experiments/`). `[NIEZMIERZONE]` not measured. `[ODRZUCONE]` measured or failed, do not use. **Untagged / `[NIEZMIERZONE]` gains = uncited claims.**
> **Open unknowns:** [docs/OPEN.md](docs/OPEN.md).
> **Target Hardware:** Low-VRAM GPU (8GB RTX 4060, Narrow PCIe 4.0 x8 Bus) + System RAM Offload + NVMe SSD.
> **Target Models:** Fine-Grained Hybrid MoE (`Qwen3.6-35B-A3B` / `Qwen3.8` / `Qwen4-35B-A3B`: 3x Gated DeltaNet : 1x Sparse Attention [QSA], 256 experts/layer, top-8 active, Shared Expert `ffn_shexp`, +20.5B PLE/Engram lookup shard).
> **Target Workload:** High-Throughput Repetitive Structured Extraction (JSON / Schema-Constrained Output).
> **Hierarchy:** Sorted from **Tier 1 (Universal Hardware/OS/Bus)** -> **Tier 7 (Weight Surgery, Kernel Patches & Agent Decision Tree)**.

---

## 🏁 Final results & recommended setup

Laptop RTX 4060 8 GB, 32 GB RAM, Qwen4-35B-A3B UD-Q4_K_M (32.8 GiB, larger than RAM, so memory-mapped). RustingStrata 1.6.1. Mostly single runs: differences under about 10 % are noise, and the same config moved by up to 30 % between server starts (bimodal decode).

**Headline metric: decode tok/s (median).** Offers/h is illustrative only (poglądowo), never a ranking key.

**Gate:** field agreement at least 97.48 % and valid JSON at least 95 %, against a hand-checked gold set of 24 offers.

**TL;DR**

- Recommended: `--tail-skip 1` under schema-constrained JSON (`response_format`). Passes the gate: field 98.11 %, valid JSON 100 %, decode 53.92 tok/s median (3 runs, 37.66 to 57.89).
- Free generation (`--spec-type ngram-mod`) decodes faster (75.8 tok/s median with tail-skip 1), but field agreement 96.97 % fails the gate.
- Under a JSON schema, grammar turns speculative decoding off: all spec variants decode flat (48.7 to 49.2 tok/s) against 49.5 tok/s baseline.

Command for schema-constrained JSON (`response_format`):

```bash
rustingstrata-windows-x86_64.exe --gpu --model <model.gguf> --ctx 4096 --think false --no-webui --kv q4 --threads 8 --vram-margin 512 --fast-cpu --tail-skip 1
```

Workload: structured JSON extraction, about 2.2k-token prompts, about 140-token outputs, 48 requests per run.

| Setup | Decode tok/s med (range, runs) | Field agreement | Valid JSON | Offers/h (poglądowo) |
|---|---:|---:|---:|---:|
| Schema (`response_format`), no tail-skip (baseline) | 44.29 (34.55 to 49.47, 4 runs) | 98.48 % | 100 % | 577.9 to 735.8 |
| Schema (`response_format`), `--tail-skip 1` | **53.92** (37.66 to 57.89, 3 runs) | 98.11 % | 100 % | 807.5 (first run), 789.5, 612.4 |
| Free generation, `--tail-skip 1` + ngram-mod | 75.8 (75.8 to 78.9, 2 runs) | 96.97 % (fails gate) | 97.9 % | 898.5 median |
| Free generation, `--tail-skip 2` + ngram-mod | 71.0 (71.0 to 71.02, 3 runs) | 97.35 % (fails gate) | 100 % | 943.2 median |
| Free generation, `--tail-skip 6` + ngram-mod | 67.9 (63.4 to 67.9, 2 runs) | 97.73 % | 100 % | 919.6 median |

Full tables, flags that did not help, theory vs measurement, gotchas and the unverified list: [docs/results/rtx4060-laptop-qwen4-35b.md](docs/results/rtx4060-laptop-qwen4-35b.md).

---

## 🟢 TIER 1: HARDWARE BUS, OS, CPU & DRIVER TUNING (Universal, All Engines)

### 1.1 Disable CUDA System Memory Fallback (PCIe Thrashing Prevention) [ZMIERZONE]
- **Measured:** `--vram-margin` 1500 and 2500 MB lower expert hit rate and decode (see [vram-margin.md](docs/experiments/vram-margin.md)). 512 vs 300 vs 1024 not measured in 1.6.1. Recommended command uses `--vram-margin 512`.
- **Gain (NIEZMIERZONE, uncited):** Prevents `90%` speed cliff (`55 tok/s` -> `4 tok/s` stall).
- **Why:** Narrow PCIe 4.0 x8 bus (~14.5 GB/s real bandwidth). OS/driver transparent VRAM paging thrashes PCIe bus on minor VRAM spikes.
- **How:** Forces hard VRAM boundary so the inference engine manages host/device memory explicitly without OS driver swap.
- **Apply:**
  - `NVIDIA Control Panel`: `Manage 3D Settings` -> `CUDA - Sysmem Fallback Policy` = `Prefer No System Fallback`.
  - `RustingStrata`: `--vram-margin 512` (measured). `1024` was the older Windows value, not measured in 1.6.1.

### 1.2 Pinned Host Memory for Direct Async DMA + PLE Shard Isolation [NIEZMIERZONE]
- **Gain:** `+25–45%` RAM->VRAM transfer speed; unblocks CPU threads during GPU DMA reads.
- **Why:** Default `mmap` prevents GPU DMA (`cudaMemcpyAsync`) from reading RAM directly, forcing CPU staging buffer copies.
- **How:** Locks routed expert pages in physical RAM (pinned / `HostAlloc`), allowing GPU Copy Engine to pull missed experts asynchronously in background while Tensor Cores compute current layer.
- **Apply:**
  - *Qwen4 rule (theory):* Qwen4 has a 14–20GB 2nd shard `00002-of-00002.gguf` for PLE/Engram token lookups. If RAM < 48GB, do NOT pin the PLE shard; let PLE stream lazily via `mmap` from NVMe while pinning only MoE experts.
  - `RustingStrata`: keep at least 2 GB free RAM. Measured: decode fell to 1.5 tok/s once free RAM reached 31 MiB (results Gotchas).
  - `RustingStrata`: `STRATA_PRELOAD=1` **[ODRZUCONE]**: no gain, inside run spread, no log evidence the env var applied. See [strata-preload.md](docs/experiments/strata-preload.md).

### 1.3 Physical CPU Cores Only (No SMT/HT) + 2MB HugePages + PCIe ASPM Off [NIEZMIERZONE]
- **Gain:** `+15–25%` CPU MoE compute speed; `-90%` RAM TLB (Translation Lookaside Buffer) misses; zero PCIe wake-up lag.
- **Why:**
  1. CPU MoE compute is memory-bandwidth bound, not compute-bound. HyperThreading/SMT threads thrash L3 cache and saturate the DDR4/DDR5 memory controller.
  2. Scanning 20GB of scattered experts in 4KB RAM pages causes constant CPU TLB misses.
  3. PCIe Active State Power Management (ASPM) puts PCIe lanes into micro-sleep between bursts, adding `50–200 µs` wake latency.
- **How:** Bind worker threads strictly to physical P-cores, allocate RAM in `2MB HugePages`, enable `Resizable BAR`, and disable PCIe power saving.
- **Apply:**
  - `RustingStrata`: `--threads <physical_cores>` (measured recommended run: `--threads 8`; never logical thread count).
  - `Linux`: `sysctl -w vm.nr_hugepages=12288` | `Windows`: Enable *Lock pages in memory* (`secpol.msc`) + Power Plan -> `PCI Express -> Link State Power Management = Off`.

### 1.4 Backend Selection: NVRTC CUDA vs Vulkan vs cuBLAS [NIEZMIERZONE]
- **Measured:** `--gpu` (CUDA backend) is the recommended run. Vulkan measured slower: 38.4 vs 51.7 tok/s decode (see [results](docs/results/rtx4060-laptop-qwen4-35b.md)).
- **Gain:** `Vulkan` saves `+400–800 MB VRAM` context overhead; `NVRTC CUDA` delivers `100%` peak decode/sync speed (uncited).
- **Why:** `cuBLAS` runtime eats `0.6–1.2 GB VRAM` before loading tensors; `Vulkan` allocates only strict `DEVICE_LOCAL` buffers (~100 MB overhead).
- **How:** RustingStrata NVRTC compiles lightweight JIT `.cu` kernels (`sm_89`) with zero-sync host-mapped flags.
- **Apply:**
  - `RustingStrata`: `--backend cuda` (lowest CPU<->GPU latency, used in measured runs) vs `--backend vulkan --vram-margin 512` (more free VRAM, measured slower).

---

## 🔵 TIER 2: PROMPT, PAYLOAD & CONSTRAINED DECODING ARCHITECTURE (Model/Engine Agnostic)

### 2.1 Positional Output Grammar (Pipe-Separated GBNF) & Lazy Grammar Masking [NIEZMIERZONE]
- **Gain:** `3.0x–3.5x` faster extraction per item; saves `~1 ms/token` CPU grammar overhead; stops syntax-expert switching.
- **Why:**
  1. In a 6-field JSON object, static keys/punctuation (`"tire_tread_mm":`) consume ~70% of generated tokens (35 tokens = 35 full 40-layer MoE passes). Raw values take only ~9 tokens.
  2. Standard GBNF masks all 152,000 Qwen vocabulary logits on CPU before every token.
- **How:**
  1. *Pipe-Separated GBNF:* Force model to output only raw positional values separated by `|` (`Michelin|205/55R16|2022|7.5|false`), then map `.split("|")` to JSON in host script (`0.01 ms`).
  2. *Jump-Forward (`llguidance`):* Auto-injects deterministic JSON key strings as a single prefill chunk instead of decoding token-by-token.
  3. *Lazy Grammar Masking (`RustingStrata PR #162`):* Samples greedy token on GPU first; evaluates full GBNF bitmask *only if* the greedy token violates grammar state.
- **Apply:**
  - `RustingStrata`: schema-constrained output via `response_format` (measured, see TL;DR). Pipe-separated GBNF and llguidance: not measured in 1.6.1, see [OPEN.md](docs/OPEN.md) (GBNF variants / llguidance).

### 2.2 Semantic Queue Sorting / Prompt Clustering ("Sort Your Prompts") [ODRZUCONE]
- **Measured:** sorting offers by title, `--tail-skip 1 --spec-type ngram-mod`: field agreement drops 3.8 points (93.18 %); decode 74.79 tok/s inside run spread. Not recommended. See [prompt-sorting.md](docs/experiments/prompt-sorting.md).
- **Why (theory):** Middle/deep MoE layers specialize lexically. Random input order flushes the expert cache every request.

### 2.3 Multi-Item Prompt Fusion & Parallel Continuous Batching [ODRZUCONE]
- **`--parallel` [ODRZUCONE for tok/s]:** `--parallel 4 / 8 / 16` FAIL in 1.6.1: GPU shared-memory spill (404 MiB at 4; 620 to 745 MiB at 8 and 16; gate 400 MiB). Also disables tail-skip / ngram / MTP (per project brief). See [parallel.md](docs/experiments/parallel.md).
- **Prompt fusion [NIEZMIERZONE]:** Pack 5 short inputs into 1 prompt requesting `[{"id":1,...}, ..., {"id":5,...}]`. Not measured in RS 1.6.1, see [OPEN.md](docs/OPEN.md) (prompt fusion).
- **Why (theory):** Single-item inference fetches RAM experts for 1 item at a time. Grouping N items amortizes each RAM->VRAM expert read across all N items in one step.

### 2.4 "Router Anchor" Suffix, Thinking Isolation & Plain-Text Rule [NIEZMIERZONE]
- **Gain:** Stabilizes initial decode expert routing; prevents `<think>` + GBNF crashes; preserves `79%` N-gram hit rate (uncited).
- **Why:**
  1. In recurrent Gated DeltaNet (30/40 layers in Qwen3.6/4), final prompt tokens dictate the hidden state entering decode. Variable input endings randomize router selection.
  2. Unclosed `<think>` collides with strict `{` GBNF grammar.
  3. Double-escaped JSON string inputs (`\"`, `\n`) cause *JSON Escaping Collapse* (N-gram hit rate drops `79%` -> `11%`).
- **How:** Wrap raw unescaped input in tags followed by a fixed 25-token instruction suffix (*Router Anchor*) to unify hidden state right before `{`. Disable `<think>` for extraction.
- **Apply:**
  - `Prompt Layout`: `[INPUT]\n{raw_unescaped_text}\n[/INPUT]\nExtract parameters strictly matching schema. Output valid JSON starting with {:`
  - `RustingStrata`: `--think false` (measured recommended run). Router anchor suffix vs none: see [OPEN.md](docs/OPEN.md).

---

## 🟣 TIER 3: ENGINE SELECTION & TIERED MOE MEMORY MANAGEMENT

### 3.1 Engine Selection for Constrained JSON + Tiered MoE Cache [NIEZMIERZONE]
- **Gain:** `100%` valid JSON (eliminates HTTP 502 crashes) (uncited; measured valid JSON 100 % in schema rows, see TL;DR).
- **Why:** Static layer split (`-ngl`-style) leaves GPU idle during CPU layers (theory).
- **How:** Pin all dense layers (DeltaNet, QSA, Shared Experts `ffn_shexp`) in VRAM, place routed experts (`ffn_.*_exps`) in RAM, and use remaining VRAM as a dynamic **Hot Expert Cache (`ClassLRU`)** while CPU concurrently computes cache misses.
- **Apply:**
  - `RustingStrata`: `rustingstrata serve --gpu --model m.gguf --kv q4` (`--kv q4` used in every winning measured run; `turbo4`: see 3.3).
  - `rustingstrata calibrate`: not measured, see [OPEN.md](docs/OPEN.md) (rustingstrata calibrate).

### 3.2 High CPU-Share Eviction Shield [NIEZMIERZONE]
- **Gain:** Prevents outlier/slang words from evicting core JSON experts (uncited).
- **Why:** Standard LRU evicts a warm resident expert whenever a rare word triggers a one-off cache miss.
- **How:** CPU computes sporadic missed experts on-the-fly in RAM *without* copying them over PCIe and *without* evicting resident VRAM experts (theory).
- **Apply:**
  - `RustingStrata`: expert profile preload not measured, see [OPEN.md](docs/OPEN.md) (expert-profile).

### 3.3 KV Cache Type: turbo4 vs q4 [ODRZUCONE]
- **Measured:** `--kv turbo4` with tail-skip 1 + ngram-mod (1 run): 72.16 tok/s, inside the tail-skip 1 + ngram spread. No gain. See [kv-cache-type.md](docs/experiments/kv-cache-type.md).
- **Apply:** use `--kv q4` (measured recommended run).

---

## 🟠 TIER 4: SPECULATIVE DECODING (Token-Level Lookahead)

### 4.1 N-gram Speculative Decoding (`--spec-type ngram-mod`, free generation) [ZMIERZONE]
- **Measured (free generation, 1.6.1):** ngram-mod only 60.87 tok/s (1 run) vs tail-skip 1 only 56.16 (1 run); tail-skip 1 + ngram-mod 69.50 (1 run), 75.8 to 78.9 across 2 further runs. `ngram-map-k4v` 51.01 tok/s (1 run).
- **Measured (under `response_format`):** flat. Suffix, ngram-mod and map-k4v decode 48.99 to 49.22 tok/s vs 49.47 baseline.
- **Why (theory):** Single-token decode is memory-bound by RAM expert fetches. Speculating K future tokens lets the router compute the union of experts across K tokens and fetch missed weights in one batch.
- **How:** `ngram-mod` drafts recurring JSON template/key tokens on CPU (no VRAM cost). Target model verifies the drafted block in one pass.
- **Apply:**
  - `RustingStrata`: `--spec-type ngram-mod` (free generation only; no effect under `response_format`). See [ngram-spec.md](docs/experiments/ngram-spec.md).

### 4.2 Built-in MTP (Multi-Token Prediction) [ZMIERZONE]
- **Measured:** inconsistent across series. N-mtp1 +60.8 % decode; S/Q-mtp1 and Q-mtp2 down or within noise. Under `response_format`: S-ngram-mtp 48.7 tok/s vs 49.5 baseline, class REJECTED_RAM (results Gotchas).
- **Open:** single-stream recheck with >= 5 runs, see [OPEN.md](docs/OPEN.md) (MTP single-stream recheck).
- **Apply:** flag and setup in [mtp.md](docs/experiments/mtp.md).

---

## ⚡ TIER 5: CROSS-LAYER & INTRA-LAYER EXPERT PREFETCHING (Loading Layer L+1 During Layer L Compute)

### 5.1 Cross-Layer Hidden-State Lookahead (`Pre-Gated MoE` / `LES` / `FATE`) [NIEZMIERZONE]
- **Gain:** Hides `70–85%` of PCIe 4.0 x8 transfer latency; `+30–55%` single-stream decode tok/s (uncited).
- **Why:** Normally, layer $L+1$ router waits for layer $L$ FFN + layer $L+1$ Attention/DeltaNet to finish before fetching RAM experts. Due to residual connections ($h_{L+1} = h_L + \text{FFN}(h_L)$), consecutive hidden states have `>0.85` cosine similarity (naive previous-token guessing gets only `20.7%` hit rate, whereas cross-layer hidden-state projection gets `78–88%`).
- **How:**
  1. Right after layer $L$ Attention/DeltaNet finishes (before layer $L$ MoE FFN starts), multiply intermediate hidden state $h_L$ by layer $L+1$'s router matrix: $\hat{z}_{L+1} = h_L \cdot W_{\text{gate}}^{L+1}$ (`<0.01 ms`).
  2. Dispatch `cudaMemcpyAsync` on a dedicated **DMA Copy Stream** to load predicted missing layer $L+1$ experts from Pinned RAM into VRAM *while* the **Compute Stream** executes layer $L$ MoE FFN + layer $L+1$ DeltaNet/QSA.
- **Apply:**
  - `RustingStrata (v1.3.5+)`: next-layer expert prefetch in prefill. `--chunk 512` **[ODRZUCONE]**, see [chunk.md](docs/experiments/chunk.md). Cross-layer lookahead vs baseline: see [OPEN.md](docs/OPEN.md).

### 5.2 Intra-Layer Split Execution: "Resident-First, DMA-In-Flight" (`Split-MoE Overlap`) [NIEZMIERZONE]
- **Gain:** Zero speculative misprediction waste (`100%` exact router knowledge); hides `1–2` expert transfers per layer for free (uncited).
- **Why:** Inside the *same* layer $L$, the router already knows the exact top-$k$ experts before any expert matrix multiplication begins.
- **How:** Splits layer $L$ MoE execution across parallel streams/devices:
  1. Router computes exact top-$k$ IDs for layer $L$ and checks the GPU-resident table (`0.005 ms`).
  2. **Stream A (GPU Compute):** Immediately launches CUDA kernels for the **Shared Expert (`ffn_shexp`)** + all **VRAM-Resident (Hit) Experts** (e.g., 4 of 5 experts).
  3. **Stream B (DMA Copy / CPU Hybrid):** Simultaneously fetches the **1–2 Missed Experts** from Pinned RAM via DMA (or computes them on CPU) *during* Stream A's execution, summing outputs at the layer barrier.
- **Apply:**
  - `RustingStrata`: default in `--gpu` mode (concurrent GPU hot-expert compute + parallel CPU cold-expert compute).

### 5.3 Markov Co-Activation Transition Matrix (`MEP` / Cross-Layer Affinity Prefetch) [NIEZMIERZONE]
- **Gain:** Predicts layer $L+1$ and $L+2$ experts in `0.0001 ms` (table lookup, zero matrix math) with `~75–82%` accuracy on repetitive schemas (uncited).
- **Why:** In structured JSON extraction, expert activation follows fixed cross-layer pathways: activating Expert #42 in Layer $L$ almost always triggers Expert #19 in Layer $L+1$.
- **How:** Profiles a $40 \times 256 \times 256$ transition matrix $P(E_{L+1} = j \mid E_L = i)$ on domain prompts; as soon as Layer $L$ router selects top-$k$, prefetches correlated Layer $L+1$ experts.
- **Apply:**
  - Upstream tracking: MEP (Issue #5711). Not measured, see [OPEN.md](docs/OPEN.md) (Markov MEP).

### 5.4 Double-Buffered "Ping-Pong" VRAM Staging Arena (Blueprint for AI Coding Agents) [NIEZMIERZONE]
- **Gain:** Prevents VRAM cache race conditions while prefetching Layer $L+1$ weights during Layer $L$ compute.
- **Why:** Overwriting a VRAM slot with Layer $L+1$'s expert while Layer $L$'s kernel is reading it corrupts outputs.
- **How (Kernel Pattern):** Allocate a `64 MiB` Ping-Pong scratchpad (`Buffer_Even` for layers $0,2,4...$, `Buffer_Odd` for layers $1,3,5...$). While `stream_compute` runs Layer $L$ on `Buffer_Even`, `stream_dma` copies Layer $L+1$ misses into `Buffer_Odd`, synced via `cudaEventRecord` + `cudaStreamWaitEvent`.
- **Apply:** blueprint only. Not measured in RS 1.6.1, see [OPEN.md](docs/OPEN.md) (ping-pong arena).

---

## 🔴 TIER 6: ROUTER INTERVENTION & EXPERT TAIL SUPPRESSION (MoE-Specific)

### 6.1 Runtime Top-K Router Truncation (`expert_used_count`) [ZMIERZONE]
- **Measured:** RS 1.6.1 decode/prefill runs with `expert_used_count` 6 vs model default 8. 7 experts: +1.8 % perplexity for the decode gain. Expert count vs perplexity: [expert-count.md](docs/experiments/expert-count.md).
- **Why (theory):** **Routing Tail Thrashing:** In top-8 routing, experts #1–#4 carry most softmax weight (core JSON syntax/logic). Tail experts #5–#8 carry little weight (triggered by typos/slang), causing VRAM cache misses and evictions.
- **How:** Lower `expert_used_count` from `8` to `5` or `6` at boot. Qwen's `norm_topk_prob=true` renormalizes remaining weights.
- **Apply:** flag and setup in [expert-count.md](docs/experiments/expert-count.md). Measured quality cost: see that page.

### 6.2 Conditional Route Tail Skip (`--tail-skip N`) [ZMIERZONE]
- **Measured:** `--tail-skip 1` improved decode in every paired run, by 6 % to 34 % (mechanism unverified; results Gotchas). Recommended: `--tail-skip 1`.
- **Not recommended:** `--tail-skip 2` free-generation field agreement 97.35 % (fails gate); `--tail-skip 6` widest spread (883.9 to 955.3 offers/h, poglądowo). `--tail-skip 2` was not measured under `response_format`.
- **Why (theory):** Drops low-rank tail experts *only* when they miss VRAM, executing them for free when already resident in VRAM.
- **Apply:**
  - `RustingStrata`: `--tail-skip 1`. See [tail-skip.md](docs/experiments/tail-skip.md).

---

## ⚫ TIER 7: WEIGHT SURGERY, CO-ACTIVATION LAYOUT & KERNEL PATCHES

### 7.1 Asymmetric Expert Quantization + Domain `imatrix` (`DynaExq` / `GEMQ`) [NIEZMIERZONE]
- **Gain:** `2x more experts` fit in 8GB VRAM (`+40%` Hit Rate); `50%` smaller PCIe transfers on misses (uncited).
- **Why:** Reasoning/syntax lives in dense layers (DeltaNet/QSA), router (`ffn_gate_inp`), and shared experts (`ffn_shexp`, active 100% of tokens). Routed experts (`ffn_.*_exps`) activate on ~3% of tokens.
- **How:** Generate an importance matrix on 200 domain texts; keep dense/shared tensors at higher precision in VRAM, quantize routed experts to lower bit widths.
- **Apply:** not measured in RS 1.6.1, see [OPEN.md](docs/OPEN.md) (asym expert quant).

### 7.2 Offline Training-Free Expert Pruning (`REAP` / `MAPLE`) [NIEZMIERZONE]
- **Gain:** Shrinks GGUF by `35–45%` (`21GB` -> `12GB`); VRAM Hit Rate exceeds `90%+` on 8GB GPU (uncited).
- **Why:** Out of 256 experts/layer, ~100 encode unrelated domains (poetry, chemistry) and never contribute to target JSON extraction.
- **How:** Permanently prunes 25–40% lowest-weighted experts per layer based on domain calibration, restricting router to a compact expert pool.
- **Apply:** not measured in RS 1.6.1, see [OPEN.md](docs/OPEN.md) (REAP pruning).

### 7.3 Profile-Guided GGUF Co-Activation Tensor Reordering (`mbolt`) [NIEZMIERZONE]
- **Gain:** `+31% to +52%` decode tok/s; cuts I/O ops from `28,600` to `8,500` per token (uncited).
- **Why:** Co-activated domain experts are scattered randomly across the GGUF file, fragmenting RAM/DMA reads.
- **How:** Profiles 100 domain prompts, builds an expert co-activation matrix, and physically reorders expert tensors inside the GGUF file so co-activated experts sit in contiguous memory blocks.
- **Apply:** external tool `doramirdor/mbolt`; not measured in RS 1.6.1, see [OPEN.md](docs/OPEN.md) (GGUF reorder).

### 7.4 Cache-Aware Routing Logit Bias & GPU-Graph LRU [NIEZMIERZONE]
- **Gain:** `+25–35%` VRAM Hit Rate; eliminates `40` CPU<->GPU sync roundtrips per token (uncited).
- **Why:** Router often picks a cold RAM expert over a warm VRAM expert by a trivial margin (logit `2.41` vs `2.39`), and stalls waiting for CPU LRU table updates every layer.
- **How:**
  - *Logit Bias:* add constant bonus $\lambda \in [0.15, 0.25]$ to logits of VRAM-resident experts: $z_i^{\text{new}} = z_i + \lambda \cdot \mathbb{I}(i \in \text{VRAM})$.
  - *GPU-Graph LRU:* move LRU state table into VRAM for zero-CPU-roundtrip cache management.
- **Status:** RS 1.6.1 router has no residency bias (`model.rs:1236-1247`, `kernels.cu:6067`, per project brief; not re-read here). Patch needed. See [cache-aware-routing.md](docs/experiments/cache-aware-routing.md) and [OPEN.md](docs/OPEN.md) (cache-aware routing bias).

---

## 🧭 AI AGENT DIAGNOSTIC TELEMETRY & DECISION MATRIX

> **Telemetry Activation:** `rustingstrata bench` to inspect runtime metrics.

| Observed Symptom / Metric | Root Cause Bottleneck | Immediate Agent Remediation (Priority Order) |
|---|---|---|
| **Speed drops from `50+ tok/s` to `<6 tok/s` mid-generation** | OS/Driver CUDA Sysmem Fallback triggered (VRAM overflow over PCIe x8). | **1.** Disable `CUDA Sysmem Fallback` in NVIDIA Driver (1.1).<br>**2.** Raise `--vram-margin` (1.1, measured 1500/2500 MB lower hit and decode). |
| **HTTP 502 / Broken JSON / Truncated objects** | Post-hoc schema validation failure or `<think>` colliding with `{` grammar. | **1.** Use schema-constrained output (`response_format`) (2.1, TL;DR).<br>**2.** Set `--think false` (2.4). |
| **Expert hit rate low on similar tasks** | Routing Tail Thrashing (tail experts evicting core experts). | **1.** Lower `expert_used_count` (6.1).<br>**2.** Set `--tail-skip 1` (6.2).<br>**3.** Add fixed 25-token *Router Anchor* suffix (2.4). |
| **Free generation fails field gate (`< 97.48 %`)** | Speculative / free-form output drift. | **1.** Use schema-constrained output with `--tail-skip 1` (TL;DR).<br>**2.** Do not use `--tail-skip 2` free generation (4.1, 6.2). |
| **`ngram-mod` hit rate `< 15%` on JSON** | *JSON Escaping Collapse* from double-escaped input payloads (`\"`). | **1.** Pass raw unescaped plain-text inside `[INPUT]...[/INPUT]` tags (2.4). |
| **High CPU usage (`100%`), slow RAM expert evaluation** | SMT/HyperThreading cache thrashing + 4KB page TLB misses. | **1.** Set `--threads` to physical core count (1.3). |

---

## 🏆 MASTER EXECUTION TEMPLATE (8GB VRAM + RAM OFFLOAD, RustingStrata 1.6.1)

Measured recommended run (schema-constrained JSON):

```bash
rustingstrata-windows-x86_64.exe --gpu --model Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf --ctx 4096 --think false --no-webui --kv q4 --threads 8 --vram-margin 512 --fast-cpu --tail-skip 1
```

Rejected template: `--parallel 4 --chunk 512 --kv turbo4 STRATA_PRELOAD=1` template **[ODRZUCONE]**: `--parallel` fails (1.6.1 shared-memory spill), `--chunk 512`, turbo4 and `STRATA_PRELOAD` measured no gain.
