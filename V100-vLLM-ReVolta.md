# Serving Qwen3.8-Flash-Next on Tesla V100 (SM70) with vLLM / ReVolta

## How to read this

This document describes how we serve Qwen3.8-Flash-Next, a hybrid MoE model, on four Tesla V100-SXM2-32GB GPUs (SM70, no BF16 or FP8 tensor cores) with the ReVolta vLLM fork. It covers the configuration we run, what we measured, and what we rejected. It is written for people who want to run the same model on V100 hardware and for our team. Unless a line says otherwise, throughput figures are single runs, in output tokens per second. Lines tagged n=3 report medians over 3 runs. The c1, c8 and c16 labels are the concurrency levels of the benchmark runs. Each claim carries one of seven base tags, optionally qualified:

- [measured]: taken from our own logs.
- [hypothesis, unverified]: a plausible mechanism that we have not profiled.
- [published]: cited from a model card or vLLM issue, not reproduced here.
- [unverified]: no log kept, not re-measured.
- Qualifiers: [measured, single run] = one run; [measured, v3 sampling] and [measured, v4d] name a run set. A [measured] line with no n= is one run.
- [reasoning, not measured]: design inference, no run.
- [derived]: arithmetic on tagged numbers (ratios, sums).
- [open]: unresolved; see Open items.

## TL;DR

- **What we run:** ReVolta 0.2.1 (vLLM fork, SM70), NVFP4 target weights, MTP draft `mtp-fp8`, 3 speculative tokens, TP4 + DCP2 on one node.
- **Engine:** ReVolta 0.2.1 is the engine we use. 1Cat-vLLM 1.6.0 was slower and hit a cuBLAS crash. llama.cpp was rejected.
- **Weights:** NVFP4 target (routed experts NVFP4 W4A4, the rest BF16). The SM70 MoE path runs W4A16 dequant (TurboMind). AWQ g32 collapses at c16.
- **Speculative decoding:** MTP draft, `num_speculative_tokens` 3, no per-batch map (serving config since v4c; tentative: its +12% at c16 is one run, see Recommended). Async scheduling ON. Prior serving config MTP5 per-batch `[[1,3,5],[4,8,3],[9,16,3]]`: historical, see sections 7 and 9.0.
- **DFlash2 verdict (per workload):** v2/v3 (temp 0 / 0.6) [measured, n=3]: k=2/4/7 all slower than MTP5 at every point tested (synthetic c1: best DFlash k=7 103 vs MTP5 139 tok/s). v4 (authors' sampling, 9.0, one value per cell): k=7 async +13% on single-stream categories avg c1 (158.9 vs 140.5 tok/s), but −30% c1, −28% c8, −42% c16 on translation. Serving config = MTP3 since v4c (mixed load; weak edge, see Recommended). k=3 is n=1 in v2 (reps 2–3 not run); v4 k=3 is one value per cell (3.3, 9.0).
- **Limits:** `max-num-seqs` 16 (keep it; 32 collapses at c32), `max-model-len` 98304, KV `auto` (resolves to int8, not fp8). Startup ~560 s (compile mode 3, FULL_AND_PIECEWISE).
- **Headline results:** v3 MTP5 reference (n=3 medians, not the serving config). **v4 serving config MTP3** (single runs, authors' sampling, 9.0): translation c1/c8/c16 = 160/583/842 tok/s; categories c1 avg 139.9 tok/s (MTP5 140.5, tie). **v4c** [measured]: lossless within noise floor (8.0); translation eval 5/18 invalid, run on MTP5, no MTP3 eval exists. **v4d** [measured, one run per cell]: async/sync for DFlash k7 = 1.24x categories c1, 1.13x sb_c16, 1.23x tr_c1, ~1.04x tr_c8, ~1.05x tr_c16. v3 MTP5 reference values (not v4d): synth 1024/512 c1/c8/c16 = 139/422/526 tok/s; translation c1/c8/c16 = 117/297/396 tok/s (v3 translation rows: thinking OFF, T 0.6; v4 rows (9.0): authors' sampling, reasoning low). Translation invalid scenes 22/162 (14%). No tested variant beats the v3 MTP5 reference beyond noise within v3 runs (section 7). v3 and v4 runs not comparable (see 9.0).
- **Copy:** the master serve command below, the MTP3 serving-config choice (v4c, tentative), and the `max-num-seqs` 16 limit. **Do not copy blindly:** the AWQ g32 target, `max-num-seqs` 32, and DFlash2 for this setup.
- **v3/v99/v100 additions (section 9):** [measured, one run per row, v3 sampling; superseded for c1 by v4 in 9.0] MTP5 vs no-spec speedup 1.70x (translation category) to 3.23x (math) at c1. v4 range: 1.79x (humanities) to 2.54x (extraction) per category. Goodput at c64 saturates near 0.34 req/s (MTP5) vs 0.24 req/s (no-spec) at 16k output. Thinking ON: 14 of 18 v3 samples hit the 16384-token cap. DFlash k=3/k=7 stay slower than MTP5 on 23 of 26 paired rows [measured, n=1]. Re-measured with the authors' sampling in section 9.0 (v4); the v3 numbers in this bullet are temp 0 / 0.6.
- **v4 headline (authors' sampling, section 9.0, one value per cell):** serving config for mixed load switched to MTP3 (weak edge, see Recommended; categories c1 MTP5 140.5 vs MTP3 139.9 tok/s, tie). Exceptions: MTP3 +12% at translation c16 (842 vs 751 tok/s); DFlash k=3 +13% at Spec-Bench c16 xhigh (600 vs 532 tok/s). Single-stream general: DFlash k=7 async +13% (categories avg c1 158.9 vs 140.5 tok/s, faster in all 13 categories) but −30% c1, −28% c8, −42% c16 on translation. Reasoning low = default: low 0.925 vs off 0.905 on GSM8K + MMLU-Pro (n=200 per mode: 100 GSM8K + 100 MMLU-Pro; CIs overlap); xhigh same accuracy at 2.7x mean tokens and 3.95x wall time. Lossless v4c [measured]: MTP5 mismatch 0.54–0.66% per cell, equal to nospec-row floor 0.56–0.64%, so lossless within noise (section 8.0).
- **Main caveat:** every number applies only to this exact hardware, engine, model and workload. Re-measure before reusing any conclusion (see Scope and transferability).
- **Methodology v2 (sections 7 and 8.0):** translation speedup vs no-spec at c1, v2 [superseded by v4 9.0 "Translation and Spec-Bench, tok/s" table, tr_c1 row: MTP5 2.46x, DFlash k7 async 1.73x]: MTP5 2.30x, DFlash k=7 1.27x (c8: 1.77x / 1.10x). One bench run per config. Lossless at temp 0 [measured, v4c]: greedy logprob mismatch MTP5 0.54–0.66% per cell, equal to nospec-row floor 0.56–0.64% (section 8.0). Earlier v2 exact-match (14/40, 24/80; no logprobs) not conclusive.
- **Workload scope:** synthetic and translation rows are different prompts. v3 translation rows: thinking OFF, T 0.6; v4 rows (9.0): authors' sampling, reasoning low. Thinking ON needs `max-model-len` > prompt + `max_tokens` (4.2).

## Recommended settings (decision table)
- Output tok/s, v4 unless tagged, one run per cell. Differences under ~15% are not claims (section 9 intro).

| Load / need | Pick | Measured (tok/s) | Tag |
|---|---|---|---|
| c1, general categories (13 avg) | MTP5 | 140.45 vs MTP3 139.90 (tie) | [measured] |
| c1 and c8 translation | MTP5 | c1 165.63 vs 160.28 (+3%, noise); c8 617.75 vs 582.97 (+6%) | [measured] |
| c16 translation | MTP3 | 842.03 vs MTP5 751.27 (+12%) | [measured, single run] |
| **Serving config: mixed load, 16 parallel translations** | **MTP3** (`num_speculative_tokens` 3, no per-batch map) | c16 translation 842.03 vs MTP5 751.27 (+12%); c1 160.28 vs 165.63 (−3%); c8 582.97 vs 617.75 (−6%). TENTATIVE: single run, +12% is under the 15% bar; needs n>=3 to confirm | [measured, tentative]; decision v4c |
| c1 general, single stream | DFlash k7 async (candidate) | 158.85 vs 140.45 (+13%, edge of noise) | [measured, needs 3-run medians] |
| c16 Spec-Bench | DFlash k3 (candidate) | 599.61 vs MTP5 531.85 (+13%, xhigh) | [measured] |
| Translation, any load | DFlash: never | k7 −30% c1, −28% c8, −42% c16 vs MTP5 | [measured] |
| Any load | spec on | 1.79–2.54x c1 per category (v4, 9.0 "Output tok/s, c1, per category" table); c16: MTP 1.2–2.0x; DFlash k3 1.4–1.44x; DFlash k4–k7 on translation: c1 1.7–1.9x, c8 1.5x, c16 0.9–1.03x (9.0) | [measured] |

| Reasoning need | Setting | GSM8K + MMLU-Pro, n=200 per mode (100 GSM8K + 100 MMLU-Pro) | Tag |
|---|---|---|---|
| Default | reasoning low | 0.925 [0.880, 0.954]; 714 tok mean; wall 181 s | [measured] |
| Low fails, hard multi-step | xhigh | 0.925 (no gain); 1961 tok (2.7x); wall 715 s (3.95x) | [measured] |
| Simple extraction, latency matters (extraction not in quality set) | thinking off | 0.905 [0.856, 0.938]; 814 tok; wall 213 s (slower than low) | [measured]; use-case split [hypothesis] |

| Setting | Pick | Measured | Tag |
|---|---|---|---|
| `max-num-seqs` | 16 | 32 ties at c≤16, collapses at c32 (272 synth, 332 transl) | [measured] |
| KV dtype | `auto` (int8) | float16 synth 127/399/485 vs 139/422/526; KV −31% | [measured] |
| Async scheduling | ON | v4d controlled, DFlash k7: categories c1 1.24x, sb_c16 1.13x, tr_c1 1.23x, tr_c8 ~1.04x, tr_c16 ~1.05x (9.0). Older run (3.5): +31% c1 vs OFF | [measured, v4d]; older run [unverified] |
| Translation temp | 0.6 | temp 0: +13% c1, validation 12/18 vs 16/18 | [measured, single run] |
| Sampling, model authors | thinking: T 1.0, top_p 0.95, top_k 20, min_p 0, presence 0; off: T 0.7, top_p 0.8, top_k 20, presence 1.5 | v3 translation rows: thinking OFF, T 0.6; v4 rows (9.0): authors' sampling, reasoning low | [published] |

Where it barely matters:
- Writing / roleplay / humanities c1: all spec configs 113–129 tok/s. [measured]
- MTP5 vs MTP3 at c1 translation: +3%, noise. [measured]
- KV offload off vs on: +0.5–1.7% at c1, one run each (9.8, v3). [measured]
- Thinking low vs off accuracy: 0.925 vs 0.905, CIs overlap (9.0). [measured]
- Rule: low load → longer draft (MTP5 / k7); high load → shorter (MTP3 / k3). Only 2 load points. [hypothesis]

## Master serve command

The command below is the base configuration. The flags that matter most:

- `--dtype half`: V100 has no BF16 support, so activations run in FP16.
- `--tensor-parallel-size 4 --decode-context-parallel-size 2`: TP4 with DCP2 across the four V100s on one node.
- `--max-num-seqs 16`: kept at 16. The source comment says 32 is identical at c<=16 but collapses at c32.
- `--kv-cache-dtype auto`: resolves to int8 on this stack, not fp8.
- `--speculative-config`: MTP draft with 3 speculative tokens, no per-batch map (serving config, v4c).

```bash
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True PYTORCH_ALLOC_CONF=expandable_segments:True
export NCCL_GRAPH_REGISTER=0 VLLM_SM70_AWQ_MOE_INT4_ZERO=1 VLLM_PLE_OFFLOAD_READY_TIMEOUT=1200
export LD_LIBRARY_PATH="$VENV/lib/python3.X/site-packages/nvidia/cublas/lib"   # X = venv minor, see 6.1
export TILELANG_CACHE_DIR="$QW/cache/tilelang" VLLM_CACHE_ROOT="$QW/cache/vllm"

# $TARGET = NVFP4 target view (512K YaRN view, see 2.3)
# $DRAFT  = <VIEWS>/draft-512k, MTP draft view with model.safetensors + model-kvscales-mtp.safetensors (see 2.4)
SPEC='{"method": "mtp", "model": "'"$DRAFT"'", "quantization": "modelopt_mixed", "num_speculative_tokens": 3, "draft_sample_method": "greedy", "attention_backend": "FLASH_ATTN_V100"}'
OFFLOAD='{"kv_connector": "OffloadingConnector", "kv_role": "kv_both", "kv_connector_extra_config": {"spec_name": "TieringOffloadingSpec", "cpu_bytes_to_use": 51539607552, "eviction_policy": "lru", "secondary_tiers": [], "demote_superseded_states": true, "mamba_state_slots_reference_tokens": 65536}}'

vllm serve "$TARGET" \
  --served-model-name Qwen3.8-Flash-Next-NVFP4 --host 127.0.0.1 --port 8097 \
  --dtype half --tensor-parallel-size 4 --decode-context-parallel-size 2 \
  --gpu-memory-utilization 0.956 --max-model-len 98304 --max-num-seqs 16 \
  --max-num-batched-tokens 8192 --enable-chunked-prefill --enable-prefix-caching \
  --prefix-cache-retention-interval 0 --mamba-cache-mode align \
  --kv-cache-dtype auto --no-language-model-only \
  --limit-mm-per-prompt '{"image": 16, "video": 1}' \
  --media-io-kwargs '{"video": {"num_frames": 16}}' \
  --compilation-config '{"mode": 3, "cudagraph_mode": "FULL_AND_PIECEWISE"}' \
  --structured-outputs-config '{"backend": "xgrammar"}' --seed 0 \
  --speculative-config "$SPEC" \
  --attention-backend FLASH_ATTN_V100 --prefill-pressure-token-budget 1024 \
  --prefill-pressure-threshold 1 --long-prefill-token-threshold 4896 \
  --mixed-prefill-step-latency-ms 0 --kernel-config '{"ple_disk_cascade": false}' \
  --kv-transfer-config "$OFFLOAD" \
  --shutdown-timeout 30 --enable-auto-tool-choice --tool-call-parser qwen3_coder \
  --reasoning-parser qwen3 --enable-prompt-tokens-details --sse-keep-alive-interval 15
```

- Ready probe: `curl -sf http://127.0.0.1:8097/v1/models`. Poll up to 5400 s.
- Stop: SIGTERM to process group, wait 20 s, SIGKILL. Release GPU lock.

## Scope and transferability

**General case:**

- **What transfers:** the method (identical workloads, medians of n=3, base config compared against each variant, and a concurrency sweep that looks for collapse points). Also the warning that a speculative-decoding ranking can change with the stack: DFlash vs MTP may flip (see 3.3 published results).
- **What does not transfer:** every number in this document. The choice of MTP3 (v4c, tentative) over MTP5, the DFlash2 verdict (v2/v3 historical; v4 in 9.0), and the `max-num-seqs` 16 limit. The `--dtype half` setting follows from SM70 lacking BF16 tensor cores; other GPUs with BF16 or FP8 tensor cores may need a different dtype. Other GPUs, engines, drafters, batch sizes or text types may rank the methods differently.
- **What to re-measure:** throughput at c1, c8, c16 and higher on the target GPU; each speculative-decoding method and k value against the base; the `max-num-seqs` collapse point; translation quality (invalid scene rate) on the target text type.

**Our case:**

- **Hardware:** 4× V100-SXM2-32GB, NVLink NV2 all pairs, SM70, FP16 only (no BF16 / FP8 tensor cores).
- **Engine and layout:** ReVolta 0.2.1, TP4 + DCP2, single node; limits as in the master serve command.
- **Model and drafters:** Qwen3.8-Flash-Next (hybrid GDN). Targets: NVFP4 and AWQ g32. Drafts: MTP `mtp-fp8`, AWQ-g32 MTP draft, DFlash2 official drafter.
- **Workloads:** JP/EN→PL translation (think OFF, temp 0.6) and random synthetic 1024/512.
- **What transfers within this setup:** the base config and the numbers above, for these hardware, engine, model and workload conditions only.
- **What to re-measure before reuse:** anything changed from the list above, including a different GPU, engine, drafter, batch size or text type.

## 1. Platform and engine

### 1.1 Engine: ReVolta 0.2.1 over 1Cat-vLLM and llama.cpp
- **What:** Serve on V100 with the ReVolta 0.2.1 vLLM fork, not 1Cat-vLLM or llama.cpp.
- **How:** Serve via `vllm serve` from the ReVolta venv. Use a dedicated venv; do not mix with other vLLM installs.
- **Why:** ReVolta is the SM70 vLLM fork with the kernels used here (FLASH_ATTN_V100, SM70 NVFP4 MoE, MTP on V100).
- **Purpose:** Translation c1 117 tok/s (ReVolta, n=3 median) vs 86–93 tok/s (1Cat-vLLM 1.6.0, NVFP4). 1Cat also crashes on cuBLAS.
- **Expect:** The table below ranks the engines by translation c1 speed; ReVolta is the winner.
- **Our result:** Measured on our cluster. llama.cpp rejected: reason from project notes, not measured here: not server-grade, not for server use [unverified].

| Engine | Model / quant | Transl c1 tok/s | Note |
|---|---|---|---|
| ReVolta 0.2.1 | NVFP4 + MTP5 per-batch (v2/v3 historical; serving now MTP3) | **117** (v3 reference) | Winner (historical) |
| 1Cat-vLLM 1.6.0 | NVFP4 | 86–93 | Slower, cuBLAS crash |
| llama.cpp | GGUF | n/a | Rejected |

### 1.2 CUDA ≤12.9 image, not 13
- **What:** Build or run on a CUDA 12.9 image, not CUDA 13.
- **How:** Use a CUDA 12.9 devel image. Exact tag: `nvidia/cuda:12.9.1-devel-ubuntu24.04`. `nvidia-smi` "CUDA UMD Version" is the driver ceiling, not `nvcc`. Verify with a torch CUDA init before serve.
- **Why:** CUDA 13 drops sm_70.
- **Purpose:** Keeps sm_70 kernels usable.
- **Expect:** A too-old driver fails only at the first `torch.cuda.*` call.

### 1.3 FP16 only (`--dtype half`)
- **What:** Run activations in FP16, not BF16 or FP8.
- **How:** `--dtype half` for activations. NVFP4 weights are W4A16-dequantized in the SM70 MoE path. Do not set `--kv-cache-dtype fp8` without calibrated scales (4.1).
- **Why:** No BF16 or FP8 tensor cores on V100.
- **Purpose:** Only 16-bit path with tensor cores on SM70.
- **Expect:** FP8 KV cache without calibrated scales is wrong here; see 4.1.

### 1.4 Single node, TP4 + DCP2
- **What:** Keep the whole model on one node, TP4 with DCP2.
- **How:** `--tensor-parallel-size 4 --decode-context-parallel-size 2`. One model per node. Second model → second node, or time-slice via GPU lock (6.5).
- **Why:** NVLink is intra-node only (no NVSwitch). Cross-node bandwidth unknown → keep model on one node.
- **Purpose:** Best measured layout (DCP1 rejected, section 7).
- **Expect:** [hypothesis, unverified] Without DCP each TP rank holds/reads replicated KV (few KV heads vs TP4); DCP2 shards it → fewer bytes/GPU, more capacity. Not profiled.
- **Our result:** DCP1 numbers: single run (section 7).

---

## 2. Weights and checkpoint views

### 2.1 NVFP4 target: routed experts only
- **What:** NVFP4 quantizes only the routed experts; everything else stays BF16.
- **How:** ModelOpt 0.46.0. `quant_algo: NVFP4`. Ignore list: self_attn, linear_attn, mlp.gate, shared_expert, hyper_connection, ple, lm_head, mtp. Serve a view of the base checkpoint (2.3). The model card targets SGLang on Blackwell (B300/GB300) only; its serve command is not used here.
- **Why:** Only routed experts (294,912 tensors) are NVFP4 W4A4 (E2M1, group 16, FP8 E4M3 block scales, FP32 global). Attention, QSA, GDN, mHC, shared experts, router, embeddings, LM head, vision, and all 31 MTP tensors stay BF16. PLE n-gram tables are FP8 E4M3, dequantized at load.
- **Purpose:** Checkpoint 135 GB vs 360 GB BF16 (~2.7×).
- **Expect:** Fits 4× 32 GB with KV and draft.

### 2.2 NVFP4 vs AWQ g32 target
- **What:** NVFP4 routed-expert target vs AWQ g32 target, same master command.
- **How:** Same master command, swap `$TARGET` to the AWQ g32 checkpoint. Do not pick AWQ for c≥8.
- **Why:** [measured] AWQ g32 collapses at c16: translation 259 vs 396 tok/s (NVFP4). AWQ faster only at c1 translation (123 vs 117) [measured]. Mechanism: [hypothesis, unverified] AWQ SM70 dense prefill kernel path, unwarmed shapes. Not profiled.
- **Purpose:** NVFP4 is +53% at c16 translation (396 vs 259) and +59% at c16 synth (526 vs 330). NVFP4 values: n=3 medians. AWQ values: earlier single run, not re-measured.
- **Expect:** AWQ wins only at c1 translation; NVFP4 is ahead at c8 and c16.

| Target (MTP5) | Transl c1 / c8 / c16 tok/s | Synth c16 tok/s |
|---|---|---|
| NVFP4 + MTP5 per-batch (n=3) | 117 / 297 / 396 | 526 |
| AWQ g32 + MTP5 | 123 / 289 / 259 | 330 |

- **Our result:** Confound [measured]: AWQ and NVFP4 runs used DIFFERENT MTP drafts (AWQ: own AWQ-g32 MTP fp8 draft; NVFP4: Uncensored AWQ-g32 MTP draft [unverified, conflicts with 2.x]). Target-only effect not isolated.

### 2.3 Target view and 512K YaRN views
- **What:** Build YaRN-extended rope views of target and draft, giving 512K context on the same weights.
- **How:** Materialize target overlay from base dir (symlinks, base dir must stay). Build target and draft YaRN views. Pre-flight: `$TARGET/model.safetensors.index.json` exists.
- **Why:** Native context 262144. 512K needs YaRN-extended rope views for target and draft (ReVolta README pattern).
- **Purpose:** Enables 512K context on the same weights.
- **Expect:** Master runs 98304 max-model-len.

### 2.4 MTP draft `mtp-fp8` with draft KV scales
- **What:** MTP draft converted to FP8 E4M3, with draft KV scales calibrated separately.
- **How:** Keep both `model.safetensors` and `model-kvscales-mtp.safetensors` in the draft view. Uncalibrated E4M3 draft KV is rejected at startup. Pre-flight:
  ```bash
  for f in "$DRAFT/model.safetensors" "$DRAFT/model-kvscales-mtp.safetensors"; do [ -e "$f" ] || { echo "ERR missing $f"; exit 1; }; done
  ```
- **Why:** MTP layer converted to FP8 E4M3 128×128 block, routed experts only. Draft KV scales are calibrated separately (2 scales).
- **Purpose:** Draft fits beside target. FP8 routed experts. Relative weight RMSE 0.0264 vs source.
- **Expect:** Startup fails if the draft KV scales are uncalibrated.
- **Our result:** Measured here: real translation AL 3.46–3.60 at c1 (two runs), pos1 77%. Reference point (not our workload): ReVolta test with the same NVFP4 target measured 62.5% MTP acceptance. Their test, different workload.

---

## 3. Speculative decoding

Speculative decoding uses a small drafter model to propose k tokens ahead. The target model checks all k in one forward pass and keeps the prefix it agrees with. Acceptance length (AL) is the average number of tokens accepted per step. Throughput gain depends on AL against the cost of running the drafter and of verifying k tokens, so a larger k only helps if the extra tokens are actually accepted.

### 3.1 MTP5 with per-batch k schedule

v3 schedule and result archived; see Archive (v3).

### 3.2 Tune on real text, not random tokens

- **What:** Tune speculative settings on real text, not on random token streams.
- **How:** Tune on `eval_translate.py`. Use the random-token benchmark only for raw throughput. Report AL and tok/s from the same run. The bench sends no temperature, so the generation_config default (temp 1.0) applies. [version unverified: conflicts with 8.0 v2 explicit temp]
- **Why:** `--dataset-name random` yields consecutive vocabulary IDs (gibberish), which gives different acceptance than real text.
- **Purpose:** Avoid tuning k on fake acceptance numbers.
- **Our result:** Random tokens: AL 2.33–2.75. Real translation at c1: AL 3.46–3.60 (two runs).

### 3.3 DFlash-2 block-diffusion drafter: rejected for this setup only

- **What:** DFlash-2 block-diffusion drafter, official `incoai/Qwen3.8-Flash-Next-DFlash2` (rev a22a1744; 0.6B, 5 layers, block_size 8). k is set per config (run header K=2/3/4/7).
- **How:** All kept runs use the NVFP4 target view `revolta_views_nvfp4/target-512k`, verified in serve startup logs [measured]. The view is patched with `dflash_config.target_feature_reduction=hc_mean`; view load OK in logs [measured].
- **Why:** [hypothesis, unverified] Candidate causes: verify cost of 8 tokens per step with low deep-position acceptance; the target; the V100 kernel path; the hc_mean patch. Not profiled.
- **Purpose:** Check whether DFlash-2 beats MTP5 on V100 with the NVFP4 target.
  - k=3 is n=1; reps 2–3 not run — bracketing k=2/4/7 at n=3 were all below MTP5 (v2/v3, historical). v4 reversed this for k3 at sb_c16 and k7 on single-stream categories (9.0).
- **Our result:** [measured, n=3 medians, v2/v3 sampling] DFlash slower than MTP5 at every point. v4 (authors' sampling) reverses the single-stream general case: see 9.0.
- **v2 check [measured, n=1 per config]:** DFlash k=7 is weak on Polish translation. Translation c1 out tok/s 84.93 vs MTP5 154.68 (no-spec 67.13); AL 2.10 vs 3.08. Table and speedups in section 7.

| Config | Synth c1 / c8 / c16 tok/s | Transl c1 / c8 / c16 tok/s | Invalid scenes |
|---|---|---|---|
| MTP5 per-batch (ref, NVFP4) | 139 / 422 / 526 | 117 / 297 / 396 | 22/162 (14%) |
| DFlash k=2 | 83 / 332 / 457 | 53 / 202 / 279 | 19/162 (12%) |
| DFlash k=4 | 94 / 332 / 344 | 54 / 200 / 219 | 20/162 (12%) |
| DFlash k=7 [unverified: source not in doc] | 103 / 341 / 359 | 66 / 204 / 222 | 23/162 (14%) |
| DFlash k=3 (n=1, NVFP4; not n=3 yet) | 87 / 323 / 448 | 50 / 204 / 268 | 7 invalid lines in log |

- **Validity [measured]:** invalid 12–14% in every n=3 config, MTP5 included, similar across k. Counted from `valid=False` lines: 80 of 84 invalid scenes are s3, 4 are s2. Cause not investigated.
- **Conclusion [measured]:** MTP5 best at every point. Among DFlash, k=7 is best at c1 and at synthetic c8 (translation c8 is tied with k=3 at 204). k=2 is best at c16 (synth 457, transl 279). Larger k gives higher c1 throughput (k=2 < k=4 < k=7). Validity does not separate the configs.
- **Acceptance [unverified: AWQ g32 DFlash run, no log kept, not in the table]:** window 1 AL 2.63, per-position 66.5 / 48.1 / 28.7 / 20.0%. Window 2 AL 2.09, pos1 53%. Do not compare with the NVFP4 runs above.
- **Published [published]:** model card huggingface.co/incoai/Qwen3.8-Flash-Next-DFlash2 (Oct 2026). Setup: SGLang, GB300, TP1, 3 draft tokens (block 4, "limited by the current QSA implementation"), official FP8 target. DFlash-2 beats MTP: GSM8K AL 3.26 vs 3.08; c1 368 vs 326 tok/s (AR 205). Flash-Next needs a target-feature capture patch (validated at TP1).
- **Published vLLM issue [published]:** vllm-project/vllm#55357: QSA ring assert made num_speculative_tokens 5..8 unreachable. Fix PR #54912, status unknown.
- The published DFlash-2 results (SGLang, GB300, FP8 target) and the V100 NVFP4 results are different setups. The published result does not overturn the V100 result, and the V100 result does not disprove the published one.
- **Status:** v3 verdict rejected for this setup (V100, NVFP4 target, V100 kernels). v4 (9.0): k=7 +13% on single-stream categories, −28% to −42% on translation; k=3 +12.7% on Spec-Bench c16 xhigh. Not in master. Serving config is MTP3 (v4c), not DFlash. Not deployed.

### 3.4 N-gram lookup: not runnable on this build

- **What:** N-gram lookup as the speculative drafter.
- **How:** Not runnable on ReVolta 0.2.1 (SM70, TP4) as configured. Build forces the V1 runner for ngram; the worker then fails with `NotImplementedError: Packed attention pages are laid out only by the v2 GPU model runner` (9.9). Qwen4Exp requires V2 for its QSA ring cache.
- **Why:** Qwen4Exp QSA ring cache needs the V2 runner; ngram is not supported there (9.9).
- **Purpose:** Test whether n-gram lookup adds throughput.
- **Our result:** [measured, 9.9] No throughput result: serve fails at startup/worker. The earlier no-gain figure cannot be reproduced on this build; its source is not re-checked [open].

### 3.5 Async scheduling ON

- **What:** Async scheduling, enabled.
- **How:** Do not pass `--no-async-scheduling` with full NVLink.
- **Why:** Not analyzed further; effect measured.
- **Our result:** +31% c1 vs OFF (OFF = −24%). Tested only with full NVLink; other interconnects are not recorded.

## 4. KV cache and context

### 4.1 KV `auto` now; E4M3 with calibrated QSA scales rejected
**What:** Keep KV cache dtype `auto`. The tested alternative, FP8 E4M3 with calibrated QSA K/V scales, was rejected.
**How:** `--kv-cache-dtype fp8_e4m3` + `VLLM_QWEN4EXP_QSA_E4M3_STRICT_SCALES=1`. The strict flag rejects startup on missing scales (no silent unit-scale fallback).
**Why:** E4M3 halves KV bytes vs FP16. It needs 24 calibrated FP32 QSA K/V scales; without them, unit scales can saturate E4M3.
**Our result:** None measured. QSA E4M3 pack: KV tokens +3%, synth −3..−15%, translation −3..−19% (single run, section 7). Status: rejected (section 7). KV dtype [measured]: base `--kv-cache-dtype auto` resolves to `int8` in the engine log, NOT fp8. The RadixArk NVFP4 checkpoint config declares no KV quant. float16 vs base: Available KV memory 6.22 vs 6.12 GiB; KV tokens 632,981 vs 917,194 (ratio 1.45, not 2). Model [measured]: hybrid, 48 layers = 12 full_attention + 36 linear_attention (GDN, Mamba-style state; prefix caching in Mamba `align` mode).
**Notes:** Scale packs are bound to the exact base revision; the materializer checks the base index SHA-256. On hybrid models, [hypothesis, unverified] capacity drops only 31% because the per-page/state memory of the 36 GDN layers does not shrink with KV dtype (not profiled). On GPUs without FP8 hardware (SM70 has none), [hypothesis, unverified] E4M3 conversion runs in software and is slower (not profiled).

### 4.2 max-model-len > prompt + max_tokens when thinking ON
**What:** With thinking ON, set max-model-len above prompt + max_tokens.
**How:** `--max-model-len 98304`.
**Why:** Thinking tokens count against context (max_tokens 65536 needs max-model-len >65536).
**Expect:** Avoids truncation.
**Rule:** `max-model-len ≥ prompt + max_tokens + thinking margin`.

### 4.3 CPU KV offload, 48 GiB
**What:** CPU KV offload to host RAM, 48 GiB beyond HBM.
**How:** `cpu_bytes_to_use` = 51539607552 B (= 48 GiB, verified by arithmetic). Mamba state slots reference 65536 tokens.
**Purpose:** Tiered offload with LRU, per job config.
**Expect:** Extra cache beyond HBM.
**Check:** host RAM must cover 48 GiB per node; check free RAM before serve.

---

## 5. Batching, scheduling, memory

### 5.1 max-num-seqs 16
**Why:** Matches c16 bench point.
**Our result:** max-num-seqs 32 ties to c16 and collapses at c32 (section 7).

### 5.2 Chunked prefill, 8192 batched tokens
**What:** Chunked prefill with 8192 batched tokens. Default kept.
**How:** `--enable-chunked-prefill --max-num-batched-tokens 8192` with prefill pressure knobs as in master.
**Our result:** Gain not isolated in source notes. 16384 rejected (section 7) [measured, single run]: c16 translation −16%, KV −28%. Default 8192 kept.

### 5.3 GPU memory utilization on shared nodes
**What:** Set GPU memory utilization from free VRAM on shared nodes.
**How:** `util = (min free GB − VRAM_MARGIN_GB) / total GB`, floor 0.01, abort if < 0.15. Shared-node default margin 10 GB (project config used 15). Dedicated node: 0.956.
**Purpose:** Avoids OOM against foreign jobs.
**Rule:** never kill foreign processes.

### 5.4 Compile mode 3, FULL_AND_PIECEWISE
**What:** Compile mode 3 with FULL_AND_PIECEWISE CUDA graphs.
**How:** `--compilation-config '{"mode": 3, "cudagraph_mode": "FULL_AND_PIECEWISE"}'`.
**Our result:** Startup ~560 s with this config.

---

## 6. Pitfalls and decision matrix

### 6.1 LD_LIBRARY_PATH from CUDA devel image breaks cuBLAS
- **Symptom:** `CUBLAS_STATUS_INVALID_VALUE` on every fp16 GEMM.
- **Cause:** The image sets `LD_LIBRARY_PATH=/usr/local/cuda/lib64`. Venv torch then loads the system `libcublasLt` 12.9.
- **Fix:** `LD_LIBRARY_PATH=<venv>/lib/python3.X/site-packages/nvidia/cublas/lib` (X = venv minor).
- **Check:** `ldd <venv>/lib/python3.X/site-packages/torch/lib/libtorch_cuda.so | grep cublasLt` → must resolve into the venv.

### 6.2 Structured output whitespace loop
- **Symptom:** `response_format` json_schema requests run to `max_tokens` on whitespace. ~1.5% of requests.
- **Cause:** Grammar allows unbounded whitespace. Raising `max_tokens` does not help.
- **Fix:** `--structured-outputs-config '{"backend": "xgrammar", "disable_any_whitespace": true}'`. The backend must be explicit, else arg parse fails: "disable_any_whitespace is only supported for xgrammar and guidance backends".
- **Caveat:** Measured on vLLM 0.32.0rc1. Master omits the flag. Re-test on ReVolta before relying on the fix.
- **Dead field:** Per-request `disable_any_whitespace` / `whitespace_pattern` are accepted but ignored on 0.32.

### 6.3 Acceptance looks wrong on random bench
- **Symptom:** AL 2.3–2.8 on random bench vs 3.46 on real translation.
- **Cause and fix:** random vocab IDs + temp 1.0 default; tune on real eval and set temperature explicitly. See 3.2.

### 6.4 Lowering temperature for speed
- **Symptom:** [measured, single run] temp 0 gives +13% c1 / +23% c16 tok/s vs temp 0.6.
- **Cause:** [hypothesis, unverified] Greedy skips sampling / rejection-sampling cost; temp 0 outputs are more degenerate. Not profiled.
- **Fix:** Keep temp 0.6.
- **Acceptance [measured]:** Same AL at temp 0 and 0.6 (3.61 vs 3.60), so the speedup is not from acceptance.
- **Tradeoff [measured]:** Validation 12/18 at temp 0 vs 16/18 at temp 0.6.

Sweep [measured, NVFP4, translation, single run]:

| Temp | c1 tok/s | c16 tok/s | AL c1 | Validation |
|---|---|---|---|---|
| 0 | 132 | 476 | 3.61 | 12/18 |
| 0.6 | 117 | 386 | 3.60 | 16/18 |
| 1.0 | 112 | 403 | 3.33 | not recorded |

### 6.5 Shared GPUs and locking
- **Symptom:** Serve dies mid-bench, or OOM, when another job shares the GPUs.
- **Cause:** Foreign jobs at 100% util. Image workload measured 0.10 vs 0.82 img/s on shared vs dedicated GPUs (8×). The GPU lock is per node, not shared across nodes.
- **Fix:** `flock` on `$QW/gpu.lock` around serve + bench + eval. Before serve, the job waits until max `memory.used` < 500 MiB (warns after 600 s).

### 6.6 Container exec broken → NFS queue runner
- **Symptom:** The cluster workload CLI's `workspace exec|logs` fails with "token is malformed … [claims].aud" (cli 2.26.51).
- **Cause:** Exec API auth error in the CLI (observed 2026-12-07).
- **Fix:** The pod runs `bash <NFS>/runner.sh`, which polls a `queue/` dir on the shared FS. The host sees neither pod processes nor pod GPUs; read logs from NFS files.
- **Pod notes:** `--run-as-uid` without a passwd entry → `export USER LOGNAME HOME` (else getpwuid KeyError). A `cuda:*-devel` image lacks python/git/curl → micromamba on NFS.

### 6.7 Expert parallel + custom all-reduce crash
- **Symptom:** Crash on startup.
- **Cause:** Not stated in source notes.
- **Fix:** `--disable-custom-all-reduce`.
- **Scope:** Only if `--enable-expert-parallel` is used. Master does not.

### 6.8 Decision matrix

| Symptom | Root cause | Remediation (priority order) |
|---|---|---|
| `CUBLAS_STATUS_INVALID_VALUE` on fp16 GEMM | Image LD_LIBRARY_PATH loads system cublasLt | 1. Fix LD_LIBRARY_PATH (6.1). 2. Verify with ldd. |
| AWQ g32 at c16: 259 tok/s vs 396 NVFP4 | AWQ path collapse on SM70 | 1. Switch to NVFP4 (2.2). |
| Acceptance far below expected | Random bench data or temp default | 1. Tune on eval (3.2). 2. Set temp explicitly. |
| Requests run to max_tokens on whitespace | Grammar whitespace loop | 1. `disable_any_whitespace` (6.2). 2. Re-test on ReVolta. |
| Startup rejects draft KV | Missing `model-kvscales-mtp.safetensors` | 1. Re-materialize draft view (2.4). 2. Run pre-flight. |
| Serve dies mid-bench / OOM | Foreign job on same GPUs | 1. `gpu.lock`. 2. Lower util via margin formula (5.3). |
| Thinking output truncated | max-model-len ≤ prompt + max_tokens | 1. Raise max-model-len (4.2). |
| DFlash-2 slower than MTP5 (v2/v3, historical) | verify cost at k=2/4/7, V100 path [hypothesis, unverified] | 1. Serving = MTP3 (v4c, tentative). v4: DFlash k7 wins single-stream categories, loses translation (9.0). 2. k=3 n=1 in v2 only (3.3). |
| Startup exceeds probe timeout | Compile + cudagraph capture (~560 s) | 1. Probe timeout 5400 s. 2. Keep compile mode 3. |

---

## 7. Results (v2/v3, historical; n=3-4 medians per row)

Each row is the median of repeated benchmark runs (n=3 unless the row says otherwise). Synthetic runs use random tokens, so they measure raw decode speed but are not representative for speculative-decoding acceptance. Translation runs use real Polish/Japanese scene text: 3 scenes × 6 repeats = 18 runs, temperature 0.6, thinking off. Translation tok/s includes invalid scenes.

Run counts: base 3, KV float16 4, max-num-seqs 32 4, KV float16 + max-num-seqs 24 3. Benchmark noise on V100 is ±10-20%, so differences inside the spread are not real. Base spread over 3 runs, min–max [measured]: synthetic c1 139–149, c8 412–443, c16 501–545; translation c1 107–117, c8 293–311, c16 366–425 tok/s. Deltas vs base are in brackets; deltas pending recompute vs n=3 base (methodology v2).

| Variant (runs) | Synth c1 / c8 / c16 tok/s | Transl c1 / c8 / c16 tok/s | KV tokens | Mean AL |
|---|---|---|---|---|
| **Base** (3) | **139 / 422 / 526** | **117 / 297 / 396** | **917k** (old run) | **3.33** (old run) |
| KV float16 (4) | 127 / 399 / 485 | 116 / 351 / 423 | 633k | 3.32 |
| max-num-seqs 32 (4) | 138 / 445 / 554; c24 415, c32 272 | 110 / 352 / 403; c24 318, c32 332 | 925k | 3.31 |
| KV float16 + max-num-seqs 24 (3) | 127 / 401 / 473; c24 381 | 113 / 354 / 404; c24 336 | 628k | 3.59 |

Base = v3 MTP5 reference. Deltas removed: mismatched base.

**Verdict:**
- No variant beats base beyond noise. Keep base.
- Base config (v3, not serving config): NVFP4 target + MTP5 per-batch schedule (3.1), otherwise master config.
- max-num-seqs 32 ties base up to c16 but collapses at c32 (synthetic 272, translation 332). Not adopted.
- KV float16: synthetic 127/399/485 vs base 139/422/526 tok/s, KV tokens 633k vs 917k, no gain. Rejected.
- KV float16 + max-num-seqs 24: synthetic 127/401/473 vs base 139/422/526 tok/s, KV tokens 628k vs 917k. Rejected.

**Mechanism per variant (each line tagged):**
- Base: reference, no change.
- KV float16: [hypothesis, unverified] decode attention is memory-bandwidth bound; fp16 reads 2× the bytes of int8. Capacity drops (633k vs 917k KV tokens) because the GDN state does not shrink with KV dtype (4.1).
- max-num-seqs 32: [hypothesis, unverified] the c32 collapse comes from a batch larger than the per-batch-k table [9,16,3] / captured CUDA-graph sizes.
- KV float16 + max-num-seqs 24: [hypothesis, unverified] KV mechanism as in the float16 row; the c24 cap effect is not analyzed.
- k-tune (MTP, not DFlash; flat `num_speculative_tokens` 6 instead of per-batch `[[1,3,5],[4,8,3],[9,16,3]]`): [unverified] no mechanism proposed; single run, needs a 3-run median.
- QSA E4M3 pack: [hypothesis, unverified] SM70 has no FP8 hardware, so E4M3 conversion runs in software and is slower.
- max-num-batched-tokens 16384: [hypothesis, unverified] a larger prefill workspace takes memory from the KV pool (−28% KV).
- DCP1: [hypothesis, unverified] KV is replicated per TP rank, so more bytes are read per GPU; DCP2 shards the KV (1.4).

**Caveats:**
- Translation c8 deltas (−5..−6%) sit inside the base translation c8 spread (±76 tok/s, about ±20%).
- Mean AL is measured on a 6-sample window, so it is weak evidence. KV float16 + seqs 24 AL 3.59 vs base 3.33 is not treated as a gain.
- Identical config measured 386 vs 423 tok/s at c16 (noise).
- Translation repeat counts are recorded as 6 / 12 samples; this is not disambiguated in the source data.

**Methodology v2 results [measured]:** one bench run per config (one result JSON per run dir), so no n=3 medians. TPOT and TTFT in ms from bench JSON. CI95 = bootstrap of mean per-request decode rate (1000 resamples, seed 0). Tokenizer unavailable locally. Eval row = `eval_translate.py` c8, 18 samples per config. Method: section 8.0.

| Config | Data, temp | c | out tok/s | TPOT p50 / p90 (ms) | TTFT p50 (ms) | AL | per-request rate mean (CI95) |
|---|---|---|---|---|---|---|---|
| nospec | SB, t0 | 1 | 67.67 | 13.58 / 13.75 | 281.48 | – | 61.08 (56.98–64.78) |
| nospec | SB, t0 | 8 | 264.13 | 27.89 / 31.10 | 291.07 | – | 32.06 (31.16–32.99) |
| nospec | SB, t0.6 | 1 | 63.98 | 14.47 / 14.63 | 277.32 | – | 57.54 (53.79–60.97) |
| nospec | SB, t0.6 | 8 | 258.99 | 28.37 / 31.75 | 293.12 | – | 31.34 (30.42–32.26) |
| nospec | MT, t0 | 1 | 69.91 | 13.53 / 13.58 | 279.11 | – | 66.16 (63.72–68.11) |
| nospec | MT, t0 | 8 | 293.06 | 25.23 / 27.33 | 290.71 | – | 36.95 (35.76–37.98) |
| nospec | TR, t0.6 | 1 | 67.13 | 14.70 / 14.72 | 331.72 | – | 67.06 (66.70–67.35) |
| nospec | TR, t0.6 | 8 | 301.68 | 22.69 / 23.01 | 391.22 | – | 43.38 (43.10–43.68) |
| MTP5 | SB, t0 | 1 | 161.61 | 5.05 / 6.44 | 301.50 | 3.66 | 143.69 (128.08–158.36) |
| MTP5 | SB, t0 | 8 | 398.04 | 17.42 / 23.18 | 384.44 | 3.01 | 47.15 (45.00–49.26) |
| MTP5 | SB, t0.6 | 1 | 150.22 | 5.80 / 6.79 | 300.55 | 3.48 | 133.74 (118.75–147.53) |
| MTP5 | SB, t0.6 | 8 | 383.15 | 18.30 / 24.59 | 379.05 | 2.91 | 46.21 (43.94–48.51) |
| MTP5 | MT, t0 | 1 | 167.99 | 4.89 / 7.46 | 297.94 | 3.51 | 163.43 (152.10–174.56) |
| MTP5 | MT, t0 | 8 | 495.04 | 14.09 / 19.00 | 393.12 | 2.93 | 62.65 (58.44–66.52) |
| MTP5 | TR, t0.6 | 1 | 154.68 | 6.17 / 6.44 | 490.20 | 3.08 | 153.89 (151.43–156.44) |
| MTP5 | TR, t0.6 | 8 | 534.99 | 12.55 / 13.65 | 1195.73 | 2.73 | 77.20 (70.96–83.61) |
| DFlash k=7 | SB, t0 | 1 | 134.23 | 6.56 / 8.59 | 154.55 | 3.96 | 123.62 (112.54–134.52) |
| DFlash k=7 | SB, t0 | 8 | 375.45 | 18.63 / 27.60 | 343.80 | 3.33 | 46.47 (44.35–48.52) |
| DFlash k=7 | SB, t0.6 | 1 | 138.71 | 6.34 / 8.66 | 153.34 | 3.84 | 128.16 (114.88–140.55) |
| DFlash k=7 | SB, t0.6 | 8 | 371.99 | 19.05 / 27.97 | 339.81 | 3.25 | 46.02 (43.92–48.07) |
| DFlash k=7 | MT, t0 | 1 | 134.62 | 6.12 / 10.27 | 148.97 | 3.74 | 138.24 (128.57–148.84) |
| DFlash k=7 | MT, t0 | 8 | 463.33 | 15.47 / 21.27 | 330.20 | 3.22 | 60.09 (56.07–63.93) |
| DFlash k=7 | TR, t0.6 | 1 | 84.93 | 11.83 / 12.26 | 352.02 | 2.10 | 84.74 (81.83–88.92) |
| DFlash k=7 | TR, t0.6 | 8 | 333.27 | 20.88 / 21.72 | 665.91 | 2.02 | 47.96 (46.46–49.78) |

SB = Spec-Bench, MT = MT-Bench, TR = translation.

- **Speedup vs nospec, out tok/s ratio [measured]:** translation MTP5 2.30x at c1 (154.68 / 67.13), 1.77x at c8 (534.99 / 301.68). DFlash k=7 1.27x at c1 (84.93 / 67.13), 1.10x at c8 (333.27 / 301.68). MTP5 translation c8 TTFT p50 1196 ms vs 391 ms no-spec.
- **Validity, eval_translate c8 [measured]:** invalid_rate nospec 0.333, MTP5 0.167, DFlash k=7 0.333. Agg tok/s valid-only 75.35 / 243.40 / 106.61; all scenes 134.25 / 304.38 / 208.18 (same order).
- **Lossless at temp 0, c1 [measured, exact-match of generated text, no logprobs]:**
  - MTP5 vs nospec: 14/40 (SB), 24/80 (MT). DFlash k=7: 13/40 (SB), 20/80 (MT).
  - Batch-size control, nospec c1 vs nospec c8 (zip over first n texts; prompt order equality not checked): 19/40 (SB), 29/80 (MT).
  - First diff at median 18.1–24.2% of nospec words (MTP5 SB 18.1, MTP5 MT 18.3, DFlash SB 21.9, DFlash MT 24.2). Loops (8-gram ≥4x): 0 in every run. Spec/base word-length ratio 0.999–1.047.
  - [hypothesis, unverified] fp16 batch-shape numerics as the divergence cause. Not profiled.
  - Lossless not proven: spec match rates are close to the batch-size control, and no logprobs were kept.

**Single-run rejects (not re-run as medians):** rows show % change vs the single-run baseline of that time; deltas pending recompute vs n=3 base (methodology v2). Column format: synthetic c1/c8/c16 | translation c1/c8/c16 | KV capacity. One run each; differences under ~15% may be noise [measured, single run].

| Variant | Synth c1 / c8 / c16 | Transl c1 / c8 / c16 | KV tokens |
|---|---|---|---|
| k-tune (MTP, flat `num_speculative_tokens` 6) | −10 / −4 / −29% | −7 / +12 / −26% | −5% |
| QSA KV-scales pack (fp8_e4m3 KV) | −15 / −11 / −3% | −8 / −3 / −19% | +3% |
| max-num-batched-tokens 16384 | c16 +4% | c16 −16% | −28% |
| DCP1 | −21 / −26 / −18% | −9 / −30 / −35% | −27% |

- Rejected: DCP1, k-tune (MTP, flat 6), QSA pack, max-num-batched-tokens 16384.
- 16k-prompt run (max-num-batched-tokens 16384): c1 92, c4 129 tok/s.

---

## 8. Bench and eval templates

### 8.0 Methodology v2 (executed; results in section 7)

Executed: one bench run per config, so no n=3 medians. Method:

- **Scoring:** tok/s over valid scenes only, plus invalid rate reported separately.
- **Acceptance length:** from `/metrics` counters `vllm:spec_decode_num_drafts` and `vllm:spec_decode_num_accepted_tokens`. Take the delta before and after each run. AL = 1 + accepted / drafts.
- **Datasets:** Spec-Bench (`--dataset-name spec_bench`, 13 categories) and MT-Bench (`philschmid/mt-bench`). Run sizes (`generated_texts` lengths): Spec-Bench 40 prompts at c1, 160 at c8; MT-Bench 80 at c1 and c8. Translation prompts also via `--dataset-name custom`.
- **Load:** num-prompts = 2-4× max-concurrency (c1 4, c8 16, c16 32), plus a warmup pass before timed runs.
- **Temperature:** explicit `--temperature 0` and `--temperature 0.6` on every run [v2 method, per 8.0 heading]. `vllm bench serve` has no request seed; the eval harness has `--seed`.
- **Percentiles:** `--percentile-metrics ttft,tpot,itl,e2el --metric-percentiles 50,90,99 --save-result`.
- **Lossless check:** temp 0, spec vs no-spec. v2: exact-match, not proven (section 7), no logprobs. v4 attempt failed: `lossless_logprobs.py` requires `--tokenizer`.
- **Lossless v4c [measured]:** greedy logprobs, chat-template prompts, enable_thinking=False. Mismatch/total per server × item:
  - mtp5 server: mtp5_c1 50/9301 (0.54%), nospec_c8 213/34380 (0.62%), nospec_c1 52/9316 (0.56%).
  - nospec server: mtp5_c1 61/9301 (0.66%), nospec_c8 209/34380 (0.61%), nospec_c1 60/9316 (0.64%).
  - boundary_violations 0 in all cells. Max logprob diff not recorded.
  - Reading: MTP5 mismatch 0.54–0.66% = nospec-row floor 0.56–0.64% (batch/numeric nondeterminism). MTP5 lossless within noise floor.
- **Uncertainty:** bootstrap 95% CI (1000 resamples, seed 0) of the mean per-request decode rate (`analyze_v2.py`). Not a CI on aggregate out tok/s.

### 8.1 Throughput (synthetic)

Measures output token throughput and latency at fixed concurrency (1, 8, 16) on random prompts of 1024 input and 512 output tokens. It gives the raw decode-speed baseline for each config, independent of the text content.

```bash
for pair in 1:4 8:16 16:32; do
  c=${pair%%:*}; np=${pair##*:}
  vllm bench serve --backend openai-chat --endpoint /v1/chat/completions \
    --host localhost --port 8097 --model Qwen3.8-Flash-Next-NVFP4 --tokenizer "$TARGET" \
    --dataset-name random --random-input-len 1024 --random-output-len 512 \
    --max-concurrency "$c" --num-prompts "$np" --ignore-eos > "bench_c$c.log" 2>&1
done
```

Grep the output for: `Output token throughput`, `Mean TPOT`, `Mean TTFT`, `Failed requests`.

### 8.2 Translation (real text)

Runs the real translation workload (3 scenes × 6 repeats = 18 runs) at c1, c8 and c16. This is the workload that matters for the audiobook pipeline. Its speed and acceptance on real text differ from the synthetic numbers, so both are needed.

```bash
for c in 1 8 16; do
  python eval_translate.py --endpoint http://localhost:8097/v1 --model Qwen3.8-Flash-Next-NVFP4 \
    --scenes "$SCENES" --out "out/c${c}" --concurrency "$c" --repeat 6 \
    --max-tokens 16384 --temperature 0.6 \
    --extra-body '{"chat_template_kwargs":{"enable_thinking":false}}' > "out/c${c}.run.log" 2>&1
done
```

- Measured numbers use thinking OFF. Thinking ON needs a max-model-len margin (4.2).
- Grep `^AGG` and `ok=` for the aggregates.
- Start only after `/v1/models` responds.
- `--repeat 6`: v2 `eval_c8` output holds 18 files per config named `s{1,2,3}_r{1..6}.md` (plus `.anchored.md`). How these map to the 3 scenes × 6 repeats (18 runs) and to the n=3 medians is not confirmed (section 7 caveat: 6 / 12 samples).

### 8.3 Acceptance check

Reads the speculative-decoding acceptance lines from the server log. It matters because mean acceptance length (AL) drives the MTP speedup, and a single average hides where acceptance drops off.

```bash
grep -Ei 'acceptance|SpecDecoding' serve.log | tail -n 6 | cut -c1-300
```

- Report AL per position (pos1 … pos5), not one number.

## 9. v3, v99, v100 and v4 measurements

Each table below is copied from analyzer output (script named under each heading). One bench run per row unless stated. Noise on this box is ±10–20% (section 7), so differences under about 15% are not claims.

**Methodology caveat [measured].** v2 and v3 speed runs used temperature 0 (Spec-Bench rows) or 0.6 (translation rows). Thinking was not set in the request, so the server default applies (the v4 plan says xhigh; not confirmed in the logs read here). top_p and top_k were not set. The authors' sampling was not used: thinking ON temp 1.0, top_p 0.95, top_k 20, presence penalty 0; non-thinking temp 0.7, top_p 0.8, top_k 20, presence penalty 1.5. Rows 9.1–9.8 are therefore v3 / v99 / v100 runs [measured, v3 sampling]. The authors'-sampling re-measure is section 9.0 (v4). Where 9.0 covers the same phase, 9.0 supersedes the v3 row.

### 9.0 v4 measurements, authors' sampling [measured, one value per cell]

Setup: ReVolta 0.2.1, TP4 DCP2, NVFP4 target, 4× V100. Sampling: authors' values (thinking temp 1.0, top_p 0.95, top_k 20). Reasoning low unless a row says xhigh. `nothink` = thinking off, c1. Async arm log not pinned [open]. Sync-scheduling control run (k=7, same config, no `--async-scheduling`) is in the bullet below [measured, 17 of 17 phases].

- Async vs sync, k=7, controlled [measured, one run per cell, 17 of 17 phases]. Same box, same config except `--async-scheduling`. Sync = control run qwen38-v4d (`dflash2k7_sync`); async = v4 `dflash2k7_async`. Control run Completed (0 GPU after); end markers `V4D_DONE rc=0`, `V4_DONE rc=0`, `R4_FAILS=0`.
- Categories avg (13 cats, c1): tok/s async 158.85 vs sync 128.44 → async/sync 1.237. Per-cat async/sync range 1.12 (writing, 123.67/110.64 = 1.118) to 1.39 (reasoning, 162.87/117.15 = 1.390). AL 3.625 async vs 3.687 sync (equal within noise, so gain is per-step). step_ms (median TPOT × AL) 18.45–21.77 async vs 24.02–28.42 sync across the 13 cats.
- sb_c16_low tok/s 480.74 async vs 423.91 sync → 1.134. tr_c1 116.35 vs 94.52 → 1.231. tr_c8 444.70 vs 427.84 → 1.039 (within the ±10–20% noise, section 7). tr_c16 433.74 async vs 414.45 sync → 1.047; AL 2.395 vs 2.347; step_ms 76.24 vs 77.74 (equal within noise); TTFT median 2303.6 async vs 1772.5 sync ms (sync lower here). TTFT median: async lower in every cat and tr_c1 (e.g. tr_c1 306.1 vs 365.7 ms).
- [measured] async gain is per-step on categories (step_ms ~20% lower at equal AL) and on sb_c16_low; at tr_c16 step_ms is equal (76.24 vs 77.74) and tok/s gain is 4.7%. `VLLM_DFLASH2_LOOKUP_ADAPTIVE=0` is in both arms, so it is not the cause. Earlier cross-run step_ms and tok/s comparison against v3 removed: not comparable (sampling and dataset differ).
- Decision impact: none. Async is faster at c1 / c8 / c16 (see above), so k7 async still loses to MTP5 on translation at c1 / c8 / c16 (116.35 vs 165.63; 444.70 vs 617.75; 433.74 vs 751.27). At c16 k3 beats k7 (609.75 vs 433.74).

**Output tok/s, c1, per category** (speed report table 1a):

| Category | no-spec | MTP3 | MTP5 | DFlash k3 | k4 | k5 | k7 async |
|---|---:|---:|---:|---:|---:|---:|---:|
| coding | 67.04 | 127.75 | 128.97 | 138.23 | 148.38 | 145.88 | 154.42 |
| extraction | 65.33 | 159.30 | 166.03 | 150.39 | 169.19 | 185.72 | 182.07 |
| humanities | 66.72 | 127.04 | 119.48 | 114.72 | 119.35 | 123.83 | 129.16 |
| math | 63.73 | 150.08 | 159.75 | 141.27 | 160.22 | 171.44 | 194.40 |
| math_reasoning | 64.91 | 148.37 | 155.25 | 149.35 | 163.13 | 170.59 | 192.30 |
| qa | 66.17 | 131.84 | 125.90 | 127.87 | 133.33 | 139.55 | 144.95 |
| rag | 64.89 | 152.60 | 156.16 | 141.27 | 158.19 | 162.25 | 171.88 |
| reasoning | 65.12 | 135.82 | 132.82 | 134.74 | 153.46 | 155.53 | 162.87 |
| roleplay | 66.74 | 128.50 | 122.83 | 117.20 | 126.84 | 120.59 | 127.68 |
| stem | 66.89 | 137.14 | 133.38 | 127.67 | 137.50 | 143.57 | 152.17 |
| summarization | 64.62 | 144.13 | 146.17 | 126.64 | 130.90 | 133.46 | 149.49 |
| translation | 65.70 | 149.65 | 157.75 | 150.25 | 159.09 | 157.95 | 180.04 |
| writing | 65.94 | 126.50 | 121.39 | 112.81 | 114.81 | 119.54 | 123.67 |
| **average (13)** | **65.68** | **139.90** | **140.45** | **133.26** | **144.18** | **148.45** | **158.85** |
| ratio vs no-spec (avg) | 1.00x | 2.13x | 2.14x | 2.03x | 2.20x | 2.26x | 2.42x |

**Translation and Spec-Bench, tok/s** (speed report table 1a; `tr_*` = translation phases, `sb_*` = Spec-Bench c16):

| Phase | no-spec | MTP3 | MTP5 | DFlash k3 | k4 | k5 | k7 async |
|---|---:|---:|---:|---:|---:|---:|---:|
| tr_c1 | 67.43 | 160.28 | 165.63 | 118.20 | 122.44 | 126.84 | 116.35 |
| tr_c8 | 292.11 | 582.97 | 617.75 | 454.22 | 438.23 | 442.23 | 444.70 |
| tr_c16 | 422.43 | 842.03 | 751.27 | 609.75 | 417.77 | 379.14 | 433.74 |
| sb_c16_xhigh | 429.34 | 528.34 | 531.85 | 599.61 | 460.02 | 455.28 | 461.08 |
| sb_c16_low | 422.79 | 567.62 | 560.36 | 608.77 | 476.51 | 476.78 | 480.74 |
| nothink_c1 | 63.55 | 134.84 | 143.81 | 132.60 | 140.56 | 147.82 | 155.88 |

- Acceptance length, c1 translation (speed report 2a): MTP5 3.23, MTP3 2.71; DFlash k3/k4/k5/k7 2.26 / 2.38 / 2.55 / 2.43. Per category, AL max is DFlash k7 4.74 (math) and MTP5 3.97 (math).
- Step time, Spec-Bench c16 xhigh, step_ms = TPOT × AL (speed report 2b): MTP3 68.3, MTP5 67.2, DFlash k3 66.8; k4 98.0, k5 100.5, k7 97.5 ms.

**Quality, GSM8K + MMLU-Pro, n=200 per mode (100 GSM8K + 100 MMLU-Pro)** (quality report; Wilson 95% CI):

| Mode | Dataset | n | Accuracy | 95% CI | Mean compl. tok | finish=length | unparsable |
|---|---|---:|---:|---|---:|---:|---:|
| off | all | 200 | 0.905 | [0.856, 0.938] | 814 | 0 | 0 |
| off | GSM8K | 100 | 0.950 | [0.888, 0.979] | 429 | 0 | 0 |
| off | MMLU-Pro | 100 | 0.860 | [0.779, 0.915] | 1200 | 0 | 0 |
| low | all | 200 | 0.925 | [0.880, 0.954] | 714 | 0 | 0 |
| low | GSM8K | 100 | 0.970 | [0.916, 0.990] | 366 | 0 | 0 |
| low | MMLU-Pro | 100 | 0.880 | [0.802, 0.930] | 1063 | 0 | 0 |
| xhigh | all | 200 | 0.925 | [0.880, 0.954] | 1961 | 1 | 1 |
| xhigh | GSM8K | 100 | 0.970 | [0.916, 0.990] | 598 | 0 | 0 |
| xhigh | MMLU-Pro | 100 | 0.880 | [0.802, 0.930] | 3325 | 1 | 1 |

Wall time (summary files): off 212.6 s, low 181.1 s, xhigh 714.8 s. Seed is not recorded in the summary files.

- Reading [measured]: low vs off +2.0 pp (0.925 vs 0.905), CIs overlap; −12% mean tokens and −15% wall time. xhigh matches low in accuracy at 2.7x mean tokens and 3.95x wall time. Reasoning low = default.

**Verdicts** [measured, one value per cell; differences under about 15% are not claims]:
- Mixed load (serving config): MTP3 since v4c (TENTATIVE: single run, below the 15% bar; weak edge, c16 translation +12% for MTP3; see Recommended). Categories c1: MTP5 140.45 vs MTP3 139.90 tok/s (tie). Translation c8: MTP5 +6% over MTP3 (617.75 vs 582.97).
- Exceptions at mixed load: MTP3 +12.1% at translation c16 (842.03 vs 751.27). DFlash k3 +12.7% at Spec-Bench c16 xhigh (599.61 vs 531.85), +8.6% at low (608.77 vs 560.36).
- Single-stream general: DFlash k7 async +13% (categories avg 158.85 vs 140.45 tok/s). Faster than MTP5 in all 13 categories (+2% summarization and writing to +24% math_reasoning). +13% is at the edge of the ±10–20% noise band: 3-run medians needed before claiming it.
- Translation: DFlash k7 −30% at c1 (116.35 vs 165.63), −28% at c8 (444.70 vs 617.75), −42% at c16 (433.74 vs 751.27).
- Tail at c16 (v4, 9.6 table): DFlash k7 positions 5–7 ≈0.001 on tr_c16; MTP5 positions 4–5 ≈0.008 / 0.007, so MTP5 acts as MTP3 at the c16 tail.
- Lossless: v4 run failed (`lossless_logprobs.py` requires `--tokenizer`, see 8.0). Superseded by v4c [measured]: MTP5 within noise floor (8.0). Section 7 = v2 exact-match, not proven.
- Translation eval [measured, v4c], run on MTP5 (NOT the MTP3 serving config; no MTP3 eval exists), reasoning low, 3 scenes × 6 repeats = 18 runs. Invalid 5/18 = 0.28 vs 0.17 earlier (9.5 v99 MTP5 low, 3/18); small n, not significant. Causes: 2× finish=length (missing anchors), 2× Japanese characters left in output, 1× ellipsis paragraph. All 18 runs needed 1 retry. agg 346 tok/s, wall 495 s.

### 9.1 Per-category speedup, MTP5 vs no-spec, c1, temp 0 [measured, v3 sampling; 9.0 supersedes for c1 categories]

Archived: v3 table; key figures in Archive (v3).

### 9.2 Structured output (`response_format` json_schema) vs plain [measured]

Archived: v3 table; key figures in Archive (v3).

### 9.3 Long context, c1, 4 requests, 256 output tokens [measured]

| Input len | Config | TTFT med ms | TPOT med ms | tok/s | AL | Completed |
|---:|---|---:|---:|---:|---:|---:|
| 8192 | MTP5 | 1221.3 | 6.40 | 88.49 | 2.86 | 4/4 |
| 8192 | no-spec | 1388.8 | 13.72 | 52.26 | – | 4/4 |
| 32768 | MTP5 | 3538.4 | 6.31 | 48.76 | 2.84 | 4/4 |
| 32768 | no-spec | 4003.0 | 14.00 | 33.72 | – | 4/4 |
| 65536 | MTP5 | 4872.8 | 6.51 | 39.62 | 2.98 | 4/4 |
| 65536 | no-spec | 5769.3 | 14.34 | 27.15 | – | 4/4 |

MTP5/no-spec tok/s ratio: 1.69x (8k), 1.45x (32k), 1.46x (64k). Four requests per point: weak evidence.

### 9.4 Goodput sweep [measured]

**v4, MTP5, translation set, n=48 per rate, authors' sampling (temp 1.0, top_p 0.95, top_k 20), SLO ttft ≤ 30 s and tpot ≤ 50 ms.** Four offered rates, 0 failed requests in all four runs.

| Offered req/s | Achieved req/s | Goodput req/s | Out tok/s | TTFT median / P99 (s) | TPOT median / P99 (ms) | Duration (s) |
|---:|---:|---:|---:|---|---|---:|
| 0.1 | 0.06 | 0.03 | 756.77 | 10.4 / 202.5 | 16.87 / 20.75 | 856.8 |
| 0.2 | 0.07 | 0.03 | 771.39 | 108.1 / 298.9 | 16.69 / 19.99 | 736.4 |
| 0.3 | 0.06 | 0.02 | 766.00 | 138.0 / 448.5 | 17.25 / 20.30 | 801.3 |
| 0.4 | 0.06 | 0.02 | 779.37 | 204.2 / 457.1 | 17.18 / 20.21 | 791.3 |

- Reading [measured]: achieved rate flat at 0.06–0.07 req/s from offered 0.1 up, so saturated already at 0.1. TTFT is the binding SLO (median 10 s to 204 s, rising with offered load). TPOT P99 ≤ 20.8 ms, so TPOT ≤ 50 ms is not binding.
- The v3 c64 saturation at 0.34 req/s (below) is not reproduced in v4. v4 is a different set size (n=48) and sampling.

**v3 sweep (c64, translation set, temp 0.6, output up to 16384) [measured]**

Goodput = requests with TTFT ≤ 2 s and TPOT ≤ 50 ms, divided by run duration. 64 requests per rate, zero failures.

| Target req/s | Config | Achieved req/s | Goodput req/s | TTFT med ms | TTFT p90 ms | TPOT med ms |
|---:|---|---:|---:|---:|---:|---:|
| 0.5 | MTP5 | 0.31 | 0.15 | 2544.3 | 32960.4 | 19.49 |
| 0.5 | no-spec | 0.22 | 0.08 | 21107.5 | 99325.6 | 28.66 |
| 1 | MTP5 | 0.34 | 0.11 | 26102.0 | 79691.9 | 20.51 |
| 1 | no-spec | 0.24 | 0.07 | 46584.8 | 126168.1 | 28.70 |
| 2 | MTP5 | 0.34 | 0.11 | 39983.1 | 107818.5 | 20.48 |
| 2 | no-spec | 0.24 | 0.07 | 60827.1 | 161399.8 | 28.74 |
| 4 | MTP5 | 0.34 | 0.06 | 44256.3 | 121935.0 | 20.36 |
| 4 | no-spec | 0.24 | 0.08 | 58724.7 | 155664.0 | 28.54 |

- Saturation [measured, one run]: achieved req/s flat at 0.34 (MTP5) and 0.24 (no-spec) for targets 1, 2 and 4. Single-run saturation at 16k output.
- TPOT ≤ 50 ms holds for 100% of requests in all 8 runs (recheck: `frac<=50=1.00`). TTFT is the binding threshold.
- Goodput at looser TTFT limits (recheck, target 0.5 / 1 / 2 / 4 req/s): TTFT ≤ 30 s gives MTP5 0.268 / 0.193 / 0.144 / 0.149 req/s; no-spec 0.125 / 0.085 / 0.088 / 0.089 req/s.
- Reading: the 2 s TTFT limit is too strict for this burst (c64 against max-num-seqs 16). [hypothesis, unverified] Queueing causes the TTFT tail. Not profiled.

### 9.5 Thinking modes, eval_translate c8, 18 samples (3 scenes × 6 repeats), temp 0.6, max tokens 16384 [measured]

Archived: v3 and v99 table; key figures in Archive (v3).

### 9.6 DFlash k=3 and k=7 vs MTP5, v100 [measured, one run per row; v3 sampling, v4 in 9.0]

**v4 per-position acceptance, translation c1 and c16, authors' sampling** (bench JSON, non-warmup). Per-position = acceptance rate at positions 1..k.

| Cfg | tr_c1 AL | tr_c1 per-position | tr_c16 AL | tr_c16 per-position |
|---|---:|---|---:|---|
| MTP3 | 2.71 | 0.727 / 0.554 / 0.430 | 2.71 | 0.728 / 0.552 / 0.430 |
| MTP5 | 3.23 | 0.708 / 0.528 / 0.406 / 0.321 / 0.264 | 2.77 | 0.745 / 0.568 / 0.442 / 0.008 / 0.007 |
| DFlash k3 | 2.26 | 0.628 / 0.385 / 0.247 | 2.24 | 0.621 / 0.379 / 0.240 |
| DFlash k4 | 2.38 | 0.619 / 0.371 / 0.235 / 0.157 | 2.37 | 0.613 / 0.365 / 0.233 / 0.159 |
| DFlash k5 | 2.55 | 0.630 / 0.381 / 0.245 / 0.170 / 0.122 | 2.46 | 0.610 / 0.362 / 0.227 / 0.152 / 0.105 |
| DFlash k7 async | 2.43 | 0.587 / 0.326 / 0.193 / 0.126 / 0.088 / 0.064 / 0.048 | 2.39 | 0.621 / 0.373 / 0.238 / 0.160 / 0.001 / 0.001 / 0.001 |

- Reading [measured]: at c16 MTP5 positions 4–5 are ≈0.008 / 0.007, so the MTP5 tail acts as MTP3 there. DFlash k7 positions 5–7 are ≈0.001 at c16. k5 keeps position 5 at 0.105, so the collapse is specific to k7's deep positions.

**v3 rows (temp 0 / 0.6):**

Step = TPOT × AL.

| Row | tok/s MTP5 / k7 / k3 | AL MTP5 / k7 / k3 | TTFT med ms MTP5 / k7 / k3 |
|---|---|---|---|
| spec_bench coding c1 t0 | 212.08 / 178.62 / 172.79 | 4.36 / 4.96 / 3.33 | 202.1 / 151.0 / 295.6 |
| spec_bench math c1 t0 | 227.40 / 204.79 / 182.94 | 4.90 / 5.89 / 3.63 | 244.3 / 152.7 / 290.2 |
| spec_bench math_reasoning c1 t0 | 213.55 / 190.52 / 176.31 | 4.93 / 5.56 / 3.57 | 304.9 / 150.4 / 290.7 |
| spec_bench extraction c1 t0 | 130.41 / 127.09 / 112.93 | 5.40 / 6.04 / 3.71 | 307.3 / 264.2 / 291.3 |
| spec_bench writing c1 t0 | 132.03 / 103.88 / 125.33 | 2.72 / 2.82 / 2.42 | 244.7 / 145.0 / 292.2 |
| spec_bench translation c1 t0 | 74.14 / 83.35 / 60.84 | 4.28 / 4.19 / 3.06 | 179.1 / 138.9 / 283.3 |
| spec_bench full c16 t0 | 491.19 / 384.66 / 465.32 | 3.00 / 3.33 / 2.94 | 626.6 / 394.0 / 413.2 |
| spec_bench full c16 t0.6 | 477.05 / 378.41 / 434.00 | 2.91 / 3.29 / 2.92 | 592.6 / 396.1 / 426.4 |
| translation_custom c16 t0.6 | 656.20 / 340.17 / 487.91 | 2.71 / 2.01 / 1.92 | 4601.3 / 2733.3 / 1315.4 |
| STRUCT extraction c1 t0 | 124.97 / 72.35 / 133.30 | 3.53 / 5.17 / 3.29 | 305.6 / 274.7 / 290.9 |
| STRUCT extraction c16 t0 | 402.19 / 161.35 / 415.97 | 3.14 / 3.44 / 3.22 | 1245.3 / 1623.7 / 1389.3 |
| STRUCT translation_custom_20 c1 t0.6 | 151.86 / 68.80 / 101.56 | 3.08 / 2.12 / 1.95 | 507.2 / 358.9 / 364.9 |
| STRUCT translation_custom_20 c16 t0.6 | 584.15 / 281.28 / 504.06 | 2.73 / 2.00 / 1.93 | 4671.8 / 2235.2 / 1831.3 |

- translation_custom c1 and c8 rows are absent in v100 (not run). Translation_custom c16 and Spec-Bench translation are different sets.
- Scoreboard [measured]: DFlash beats MTP5 in 3 of 26 paired rows. Best k7: spec_bench translation c1 +12.4%. Best k3: STRUCT extraction c1 +6.7%. k7 is as low as −59.9% (STRUCT extraction c16). MTP5 is faster in 23 of 26 pairs.
- Step time, ms per verify step [measured, step_table.py]:

| Row | MTP5 ms/step (AL) | k7 ms/step (AL) | k3 ms/step (AL) |
|---|---|---|---|
| cat_coding c1 | 18.2 (4.36) | 26.5 (4.96) | 17.0 (3.33) |
| cat_math c1 | 18.6 (4.90) | 25.6 (5.89) | 17.1 (3.63) |
| sb_c16_t0 | 87.9 (3.00) | 129.9 (3.33) | 90.9 (2.94) |
| tr_t06_c16 | 46.3 (2.71) | 79.7 (2.01) | 49.4 (1.92) |
| so_tr20_c16 | 54.4 (2.73) | 87.5 (2.00) | 46.5 (1.93) |

- Reading [measured, derived]: k3 step cost ≈ MTP5 (17.0 vs 18.2 ms at cat_coding c1). k3 gains less AL (3.33 vs 4.36). k7 step cost is 1.46x MTP5 at cat_coding c1 (26.5 vs 18.2). AL gain does not cover it.
- [hypothesis, unverified] Causes: drafter verify cost, V100 kernel path. Not profiled.
- Per-position acceptance, `spec_decode_per_position_acceptance_rates` from bench JSON [measured]:
  - sb_c16_t0 MTP5: 0.816 / 0.655 / 0.523 / 0.003 / 0.002
  - sb_c16_t0 k7: 0.819 / 0.635 / 0.490 / 0.381 / 0.002 / 0.001 / 0.001
  - so_ext_c16 k7: 0.822 / 0.609 / 0.482 / 0.421 / 0.034 / 0.034 / 0.034
  - tr_t06_c16 k7: 0.483 / 0.253 / 0.158 / 0.110 / 0.001 / 0.001 / 0.001
  - tr_t06_c16 MTP5: 0.756 / 0.552 / 0.389 / 0.006 / 0.005
- At c16, k7 positions 5–7 are ≈0. Position 4 is not dead (0.11–0.42). The earlier wording "positions 4–6 dead" is wrong for position 4.
- Forced sync scheduling [measured]: `Using synchronous scheduling by default for dynamic DFlash.` (r100 DFlash k7 serve log, line 32). Effect on tok/s not isolated [unverified]. Which log backs the 9.0 async arm is not pinned [open]. The 1.24x result (9.0) depends on it.
- Not comparable with the authors' published setup [published, model card; see 3.3]: SGLang, TP1, FP8 target, 3 draft tokens, temp 1.0, MTP baseline 3 tokens (v4 plan). Our runs: ReVolta, TP4 DCP2, NVFP4 target, temp 0 and 0.6, MTP5. The published result neither confirms nor refutes these rows. v3 verdict on this setup: MTP5 faster in 23 of 26 paired rows. The v4 verdict per workload is in 9.0.

### 9.7 Translation c1 / c8 / c16, bench serve, translation set, temp 0.6, max out 16384 [measured, one run; v3 sampling; 9.0 tr_* is a separate run set]

Archived: v3 table; key figures in Archive (v3).

### 9.8 KV offload on vs off, no-spec [measured, one run each, different runs]

Archived: v3 table; key figures in Archive (v3).

### 9.9 Not possible on this build (ReVolta 0.2.1, SM70) [measured unless tagged]

| Feature | Result | Evidence |
|---|---|---|
| suffix | Refused at startup | `NotImplementedError: Qwen4Exp speculative decoding supports only its native MTP checkpoint, DFlash drafters and linear n-gram proposers`. Result dir empty. |
| ngram | Auto-falls to V1 runner, worker fails | Startup: `ReVolta SM70 QSA TP4 profile: Model Runner V2 does not yet support ngram/ngram_gpu speculative decoding; automatically selecting Model Runner V1. Qwen4Exp requires V2 for its QSA ring cache and rollback-safe ...`. Worker: `NotImplementedError: Packed attention pages are laid out only by the v2 GPU model runner` (RuntimeError follows). Same error in a second run's logs. |
| thinking_token_budget | HTTP 400 | v101 budget probe: `HTTP 400` and `thinking_token_budget is not yet supported by the V2 model runner. Run vLLM with VLLM_USE_V2_MODEL_RUNNER=0 to use thinking_token_budget.` Startup warning: `Model Runner V2 does not yet support the thinking_token_budget request parameter.` The v99 budget probe produced no result: `curl: command not found` on the remote host. |
| batch-invariant | Env flag exists; "SM80+ only" not verified | `VLLM_BATCH_INVARIANT` defined in the vLLM env file. Serve log shows `SM70 channel-FP8 QPN8 M=9..32 batch-invariant two-row-tile/chunked candidate enabled`. This conflicts with a blanket SM80+ limit. [unverified] Not tested here. |

- Section 3.4 (earlier no-gain figure) cannot be reproduced on this build: the runner fails (row above). Its source is not re-checked here. [open]

### 9.10 Still open for v4

- Done in 9.0 with authors' sampling: categories c1, Spec-Bench c16, translation c1/c8/c16, nothink c1, quality (off/low/xhigh). Done since: 9.4 v4 goodput (MTP5 only), 9.6 v4 per-position.
- Still v3-only: 9.2 (structured output), 9.3 (long context), 9.4 (c64 goodput sweep), 9.5 (thinking modes), 9.6 (step-time table), 9.8 (KV offload). Re-measure with the authors' sampling.
- v4 tr_* vs v3 tr_t06 dataset (9.7): whether they are the same set is not checked [open].
- Goodput v4: MTP5 translation at offered 0.1–0.4 req/s (9.4). Other configs: not run in this pass [open].

## Archive (v3)

Superseded v3 tables, condensed. All figures: v3 sampling (temp 0 / 0.6), one run per row. Where 9.0 covers the same phase, 9.0 supersedes.

- **§3.1 MTP5 per-batch schedule** `[[1,3,5],[4,8,3],[9,16,3]]` (batch 1–3 → k=5; batch 4–16 → k=3). +16% c1 vs MTP without schedule [unverified]. Superseded by MTP3 serving config (v4c).
- **§9.1 Per-category MTP5 vs no-spec, c1:** speedup 1.70x (translation) to 3.23x (math); zero failed requests in 39 runs. v3, superseded for c1 categories by 9.0.
- **§9.2 Structured output (json_schema vs plain), c1:** MTP5 schema vs plain −6% extraction (123.54 vs 131.20 tok/s), ~0% translation (154.69 vs 154.27). c8 gap larger in one run (extraction 390.33 vs 284.64; translation 495.12 vs 546.24). Single run, not interpreted. Not re-measured with authors' sampling (9.10).
- **§9.5 Thinking modes, eval_translate c8, n=18:** invalid MTP5 thinking OFF 6/18; thinking ON (effort unset) 14/18, all 14 finish=length; v99 MTP5 low 3/18, medium 5/18. Gaps not significant at n=18. Not re-measured with authors' sampling (9.10).
- **§9.7 Translation bench serve, c1/c8/c16:** MTP5 152.68 / 536.80 / 656.20 tok/s (c16 TTFT med 4601.3 ms); no-spec c1 67.17, c8 306.55; DFlash k3 c16 487.91, k7 c16 340.17. Different harness from section 7 eval rows; not interchangeable. 9.0 tr_* is the newer run set.
- **§9.8 KV offload off vs on, no-spec:** off +0.5% to +1.7% tok/s at c1 across 13 categories; translation c1 +0.7%, c8 −3.9%. Inside the ±10–20% spread; no measurable c1 effect.

---

## Open items / to verify

Each item gives what is open, why it matters, and what would settle it.

1. **rc=1 in v1 translation logs while the aggregate is ok** (section 7 caveats). What: v1 blocks logged rc=1 in the bench wrapper. The wrapper fix is reported done for v2; `grep` finds no `rc=` string in any v2 log. Why: v1 translation numbers counted failed blocks as ok. Settled by: finding the cause of the v1 rc=1 blocks in the v1 wrapper logs.
2. **QSA ring assert (vllm#55357) and relevance to ReVolta k limits; status of fix PR #54912.** Why: may cap usable speculative k. Settled by: checking whether the assert triggers at our k values and whether PR #54912 is in the vLLM version in use.
3. **3-run medians for single-run items:** DCP1; QSA pack fp8_e4m3; max-num-batched-tokens 16384; k-tune (MTP, flat `num_speculative_tokens` 6); temp sweep (6.4). Why: single runs sit inside the ~15% noise, so these rejects are provisional. Settled by: 3-run medians.
4. **AWQ vs NVFP4 with the same MTP draft** (confound, 2.2). Why: the current comparison mixes quantization with the draft model. Settled by: AWQ run with the same MTP draft as NVFP4, or the reverse.
5. **Cause of the invalid scene s3 not investigated.** Why: invalid scenes are included in translation tok/s, so they skew the numbers. Settled by: inspecting the s3 outputs and logs to find why the scene was invalid.
6. **Base-config KV and AL figures in section 7 not recomputed at n=3.** What: KV tokens (917k) and mean AL (3.33) come from an old run. Why: they do not match the n=3 base runs. Settled by: re-extracting KV tokens and mean AL from the n=3 base logs.
7. **No quality eval of the MTP3 serving config.** What: GSM8K/MMLU-Pro quality (9.0) and translation validity (v4c, 5/18 invalid) were run on MTP5 only. Why: the serving config is MTP3; its quality and invalid rate are unknown. Settled by: MTP3 translation eval (same 18-run protocol) and quality run with the MTP3 serving command.

