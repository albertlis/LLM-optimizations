# Qwen4-35B-A3B on a laptop RTX 4060 8 GB: results, winners and gotchas

Community run on a laptop, not the reference machine. Model: Qwen4-35B-A3B UD-Q4_K_M (two GGUF shards, 32.8 GiB), which is larger than the 32 GB of system RAM, so it is memory-mapped.
Almost every number comes from a single run. The same configuration moved by up to about 30 % between runs, so treat differences under about 10 % as noise.

## TL;DR

- **Recommended: `--tail-skip 2` with free generation (`--spec-type ngram-mod`).** Tail-skip sweep, 2026-12-08: 943.2 offers/h median over 3 runs (all within 0.8 %), field agreement 97.35 %, 100 % valid JSON. Still below the 97.48 % gate. Tail-skip 6 had the best field agreement (97.73 %) but spread 883.9 to 955.3 offers/h.
- **Schema-constrained JSON:** `--tail-skip 1` gave the best result that passed the quality gate: 807.5 offers/h on its first run. Later runs of the same command gave 789.5 and 612.4, so the spread is wide.
- **Free generation is faster, but less accurate:** `--tail-skip 1` plus `--spec-type ngram-mod` reached 932.81 offers/h (CSV value; the report says 892.9, see Open questions). Field agreement was 96.97 %, below the 97.48 % gate.
- **Speculative decoding is off under a JSON schema.** Grammar constraints disable it in the request path, so speculative flags gave no gain with `response_format`.
- **Keep at least 2 GB of free RAM.** Free RAM is the gate that matters here. One run that fell to 31 MiB free took 1249 s for a single request.

## Recommended setup

For structured JSON extraction with `response_format` (json_schema grammar):

```bash
rustingstrata-windows-x86_64.exe --gpu --model <model.gguf> --ctx 4096 --think false --no-webui --kv q4 --threads 8 --vram-margin 512 --fast-cpu --tail-skip 2
```

| Flag | Why |
|---|---|
| `--gpu` | CUDA backend. Vulkan measured slower: 38.4 vs 51.7 tok/s decode. |
| `--model <model.gguf>` | Path to your GGUF model. |
| `--ctx 4096` | Must exceed prompt plus output. The workload is about 2.2k prompt tokens plus about 140 output tokens (Gotcha 7). |
| `--think false` | Used in every winning run. Not tested on its own. |
| `--no-webui` | Used in every winning run. Not tested on its own. |
| `--kv q4` | Used in every winning run. `--kv turbo4` tested with tail-skip 1 + ngram: no gain (What did not help). |
| `--threads 8` | Used in every winning run. |
| `--vram-margin 512` | Used in every winning run. Margins of 1500 and 2500 were 2 % to 5 % slower in reruns (see What did not help). |
| `--fast-cpu` | Used in every winning run. Not tested on its own. |
| `--tail-skip 2` | Most stable setting in the tail-skip sweep (Playbook follow-ups table): 943.2 offers/h median, 3 runs within 0.8 %, 100 % valid JSON. Measured without `response_format` only. `--tail-skip 1` gave a gain in every paired run, from +6 % to +34 % (Gotcha 8). Mechanism unverified. |

For free generation (no `response_format`), add `--spec-type ngram-mod`. The fastest measured setup is `--tail-skip 2 --spec-type ngram-mod`: 943.2 offers/h median, field agreement 97.35 %, below the strict gate of 97.48 %. Use it only if about 97 % field agreement is acceptable, with client-side JSON validation.

Before a long run:

> [!WARNING]
> **Bimodal decode.** Identical arguments landed in a slow mode (34.9 to 39.6 tok/s) or a fast mode (47.4 to 49.4 tok/s), depending on the server start. A whole run stays in one mode. Measure several server starts, not one.

> [!WARNING]
> **RAM below 2 GB causes thrash.** With a memory-mapped model larger than RAM, decode fell to 1.5 tok/s once free RAM reached 31 MiB. Keep at least 2 GB free, and do not run two heavy disk jobs at once.

> [!NOTE]
> **Process priority is inherited.** Processes launched from Claude Code, or from any BelowNormal parent, run at BelowNormal. Launch the server outside such a parent. Recommended but not tested: `start /high /affinity FF` (syntax not run). Forcing High after start did not remove the slow mode (Gotcha 3).

## Results

Status labels used in the tables:

- **Clean**: decode within 8 % of the reference for that day, no documented load on the machine, enough free RAM.
- **Suspect**: outside that band, or no repeat run, or no telemetry.
- **Rejected (low RAM)**: free system RAM below 2048 MiB during the run.

### Structured JSON with grammar (`response_format`)

Workload: structured JSON extraction from short marketplace listings, about 2.2k-token prompts, about 140-token outputs, 48 requests, concurrency 1. Quality is field agreement with a hand-checked gold set of 24 offers. Gate: field agreement at least 97.48 % and JSON valid at least 95 %. Exact match against the baseline is recorded for information only.

| Setup | Offers/h | Field agreement | Valid JSON | Status |
|---|---:|---:|---:|---|
| Baseline (4 runs) | 577.9 to 735.8 | 98.48 % | 100 % | Suspect |
| Tail-skip 1 (3 runs) | **807.5** first run; 789.5 and 612.4 later | 98.11 % | 100 % | Clean / suspect |
| Expert count 7 | 744.3 | 98.48 % | 100 % | Clean |
| Six speculative variants | 706.9 to 731.3 | 97.73 to 98.11 % | 100 % | Suspect or rejected (low RAM) |

All six speculative variants decoded at 48.7 to 49.2 tok/s, flat against 49.5 tok/s for the baseline in the same session. See Gotcha 1.

### Free generation (no schema, client-side JSON validation)

| Setup | Offers/h | Field agreement | Valid JSON | Status |
|---|---:|---:|---:|---|
| Tail-skip 1 + ngram-mod (fastest before sweep) | **932.81** (CSV) / 892.9 (report) | 96.97 % | 97.9 % | Clean (spec), single run |
| ngram-mod only | 864.9 | 96.97 % | 100 % | Clean (spec) |
| Tail-skip 1 only | 817.1 | 96.97 % | 100 % | Clean |
| Multi-token prediction 1 | 785.5 | 98.11 % | 100 % | Clean |
| Suffix | 864.17 (CSV) / 804.2 (report) | 98.48 % | 100 % | Clean |
| ngram-map-k4v | 773.8 | 97.73 % | 100 % | Clean |
| Baseline, no speculation | 578.6 | 96.97 % | 100 % | Suspect |

- Field agreement of 96.97 % is identical to the baseline with no speculation and no grammar. Speculative decoding verifies drafts against the target model, so it does not change the output. The drop from the grammar runs (98.11 %) comes from free-form generation.
- The gap to suffix (98.48 %) is about 1.5 percentage points, a few fields on one run. Likely noise.
- A client-side retry fixes invalid JSON only (97.9 % valid), not wrong field values, so it will not raise field agreement.
- Retry cost: 932.81 offers/h is measured without retries. Counting every retry as a full extra request: 2.1 % invalid gives 932.81 / 1.021 ≈ 914 offers/h, and 4 % gives ≈ 897 offers/h. Both still beat suffix (864 offers/h; CSV value 864.17).

### Playbook follow-ups (tail-skip sweep, KV, preload, sorting)

Free generation, 48 requests per run, no `response_format`, RustingStrata 1.6.1, 2026-12-08 17:59 to 18:50. `+ ngram` = `--spec-type ngram-mod`. Free RAM at least 2985 MiB in every run. All rows OK. Offers/h: each run, then the median.

| Setup | Runs | Offers/h (runs → median) | Field agreement | Valid JSON |
|---|---:|---|---:|---:|
| tail-skip 1 + ngram | 2 | 848.76, 948.22 → 898.5 | 96.97 % | 97.9 % |
| **tail-skip 2 + ngram** | 3 | 943.23, 948.66, 941.67 → **943.2** | 97.35 % | 100 % |
| tail-skip 4 + ngram | 2 | 911.51, 910.38 → 910.9 | 97.35 % | 100 % |
| tail-skip 6 + ngram | 2 | 955.27, 883.91 → 919.6 | 97.73 % | 100 % |

- tail-skip 2 is the most stable setting: 3 runs within 0.8 %. Tail-skip 6 has the best field agreement (97.73 %) but the widest spread (883.9 to 955.3 offers/h).
- Decode medians (tok/s) fall as tail-skip rises: 75.8, 71.0, 66.9, 67.9 for tail-skip 1, 2, 4, 6. Offers/h still rises. Hypothesis: output is shorter and cleaner. 100 % valid JSON means no retries.
- KV turbo4, `STRATA_PRELOAD=1` and offers sorted by title: no gain or worse, see What did not help.

### Decode and prefill (RustingStrata 1.6.1)

Decode tok/s at context lengths 512, 4096 and 16384 tokens. One run per row, rerun session 2026-12-08 10:27 to 10:38. "6 experts" means `expert_used_count` 6; the model default is 8.

| Setup | 512 tokens | 4096 tokens | 16384 tokens |
|---|---:|---:|---:|
| Default (8 experts) | 33.97 | 34.70 | 37.64 |
| 6 experts | **36.04** | 33.95 | **38.23** |
| 7 experts | 35.17 | **38.31** | 38.00 |

- Change vs default at 512 / 4096 / 16384: 6 experts +6.1 % / -2.2 % / +1.6 %; 7 experts +3.5 % / +10.4 % / +1.0 %. Single runs. Only 7 experts at 4096 (+10.4 %) is above the 10 % noise band, and it is one run.
- Prefill at 4096 is not comparable across rows. The first configuration in a session prefills low (Gotcha 4). Prefill numbers are in the raw tables.
- The earlier session the same morning (2026-12-08 04:24, same configs) gave default decode 37.41 / 39.61 / 42.13 tok/s at 512 / 4096 / 16384. The whole day moved by about 10 % to 15 % between sessions. Cause unverified.

### Quality cost of fewer experts (perplexity)

RustingStrata, 512-token chunks, 36 chunks. Single text set, one run per row, no error bars.

| Setup | Perplexity | Change vs default | KL divergence (nats) | Top-1 agreement |
|---|---:|---:|---:|---:|
| Default (8 experts) | 4.9543 | - | - | - |
| 4 experts | 6.3857 | +28.9 % | 0.3694 | 76.56 % |
| 5 experts | 5.6311 | +13.7 % | 0.2083 | 82.09 % |
| 6 experts | 5.2251 | +5.5 % | 0.1150 | 86.49 % |
| 7 experts | 5.0450 | +1.8 % | 0.0587 | 90.46 % |
| 10 experts | 4.8573 | -2.0 % | 0.0570 | 91.28 % |
| 12 experts | 4.8536 | -2.0 % | 0.0909 | 88.67 % |
| 16 experts | 4.9587 | +0.1 % | 0.1555 | 85.08 % |

7 experts is optional, not the default: +1.8 % perplexity for the decode gain above.

### llama.cpp (decode proxy only, build 13035)

Single runs. Baseline decode 32.46 tok/s, field agreement 98.10 %. No offers/h was measured for these rows.

| Setting | Decode tok/s | Change vs baseline | Field agreement | Status |
|---|---:|---:|---:|---|
| Baseline | 32.46 | - | 98.10 % | Reference |
| 5 experts (`expert_used_count=5`) | **39.90** | +22.9 % | 97.00 % | Suspect (config change, no repeat) |
| 6 experts (`expert_used_count=6`) | 37.64 | +16.0 % | 97.30 % | Suspect (config change, no repeat) |
| 8 experts | 34.16 | +5.2 % | 98.10 % | Clean |
| 12 threads (`-t 12`) | 34.26 | +5.5 % | 98.10 % | Suspect (no telemetry) |
| Option `G-mib0-share0.5` (internal label) | 33.71 | +3.9 % | 98.10 % | Clean |
| `-b 2048 -ub 2048` (F-b2048-ub2048) | 33.54 | +3.3 % | 98.50 % | Clean |
| KV cache f16 | 33.02 | +1.7 % | 98.10 % | Clean |
| KV cache q8_0 | 32.36 | -0.3 % | 98.50 % | Clean |
| `-lm mlock` | 32.28 | -0.6 % | - | Suspect (no telemetry, n=1) |
| Option `B-cmoe` (internal label) | 30.21 | -6.9 % | 98.10 % | Suspect (no telemetry) |
| ngram-mod draft | 26.54 | -18.2 % | 97.70 % | Suspect; draft acceptance 20 % |
| dflash2 draft on CPU, n = 3 / 5 / 7 | 21.76 / 17.53 / 13.40 | -33 / -46 / -59 % | - | Suspect (no telemetry); acceptance 34.9 / 23.8 / 16.7 % |

The 5- and 6-expert rows change model routing. They are a quality trade, not a pure speed-up.

Experts 6 (override) versus baseline, same build:

```bash
llama-server -m <model.gguf> -ngl 99 -c 8192 -b 2048 -ub 512 -t 8 --reasoning-format none -fa on --jinja -ncmoe 34 --override-kv qwen4exp.expert_used_count=int:6 --host 127.0.0.1 --port 8099
```

```bash
llama-server -m <model.gguf> -ngl 99 -c 8192 -b 2048 -ub 512 -t 8 --reasoning-format none -fa on --jinja -ncmoe 34 --host 127.0.0.1 --port 8099
```

`-ncmoe 34` sets how many MoE layers stay on the CPU (model block count 41). The value is the bench's recorded best setting.

## What did not help

| Trick | Result | Why / status |
|---|---|---|
| RustingStrata `--mtp 2`, `--mtp 4` (1.5.0) | 51.19 / 51.78 tok/s vs 51.72 base (-1.0 % / +0.1 %) | Logs have no drafted or accepted counters, so speculation is not observable. Hypothesis |
| `--spec-type ngram-mod` on free generation | 69.5 tok/s (single run) vs 56.2 without it | Gain only without grammar (Gotcha 1) |
| `--spec-type ngram-mod`, suffix, map-k4v under `response_format` | 48.99 to 49.22 tok/s vs 49.47 baseline | Flat. Acceptance not logged under grammar. Hypothesis |
| `--draft-model` (dflash2) | 51.21 tok/s vs 51.72 (-1.0 %) | Log says "registered candidate", which does not prove load or use. Diagnosis quoted from bench notes; source not read. Hypothesis |
| `--chunk 512` | 55.16 tok/s (+6.7 %), but 1.5.0 phase 2 offers/h -12.2 % | Prefill-drop mechanism not measured. Hypothesis |
| `--parallel 4 / 8 / 16` | Fails: GPU shared-memory spill (404 MiB at 4; 620 to 745 MiB at 8 and 16) | Measured failure; gate is 400 MiB |
| `--fixed-experts` | 36.49 tok/s (-30.2 %), expert hit rate 13.7 % | Confirmed as a placement effect (hit rate), not routing |
| `STRATA_PRELOAD=1` | 52.63 tok/s (+0.7 %), offers/h +5.7 % | Cold-start page-in theory; no disk measurement. Hypothesis |
| `--kv turbo4` (tail-skip 1 + ngram, 1 run) | 914.47 offers/h, field 96.97 %, valid 97.9 % | No gain: inside the tail-skip 1 + ngram spread (848.8 to 948.2). Single run |
| `STRATA_PRELOAD=1` (tail-skip 1 + ngram, 1 run) | 906.28 offers/h, field 96.97 %, valid 97.9 % | No gain: inside the same spread. No log evidence the env var applied. Single run |
| Offers sorted by title (tail-skip 1 + ngram, 1 run) | 939.67 offers/h, field 93.18 %, valid 97.9 % | Field agreement drops 3.8 points. Not recommended (playbook 2.2 not supported) |
| Arena pin (`Q-arena-pin`) | 39.72 tok/s in the slow mode, same as base | No gain. Cause unverified |
| Prefill on CPU (`Q-prefill-cpu`) | 39.49 tok/s in the slow mode, same as base | No gain. Cause unverified |
| `--vram-margin` 1024 / 1500 / 2500 | 1.5.0: 1024 gave -1.4 %. 1.6.1: 1500 and 2500 gave -2 % to -5 % in reruns, up to -13 % in earlier single runs | Magnitude not reproduced. Margin rows also show lower VRAM (5131 to 6783 MiB vs 7286 at margin 512) and lower free RAM. Unverified |
| llama `--spec-type draft-dflash2`, draft on CPU (`--spec-draft-ngl 0`) | -33 % to -59 %; acceptance falls as n rises | Draft-on-CPU cost hypothesis; no draft timing logged. Hypothesis |
| llama `--spec-type draft-mtp` | Fails to load: cudaMalloc 225.27 MiB out of memory on device 0, even with `--spec-draft-ngl 0`. With ngl 99 the MTP weights alone are 753.57 MiB | Measured startup failure |
| llama `-ub 2048` | 33.54 tok/s (+3.3 %), prefill 163 tok/s (base 166) | No prefill gain |
| llama `-np 4 -c 8192` | Fails: request of 2143 tokens exceeds the 2048-token slot context | Measured |
| llama `-lm mlock` | 32.28 vs 32.46 tok/s (-0.6 %), VRAM -197 MiB | No measurable effect at n=1 |
| llama `--moe-cache-mib` 2000 / 3200 | Fails: cudaMalloc out of memory at load | Measured |

## Gotchas

1. **Grammar disables speculative decoding.** Confirmed in source; the mapping from the request to the flag was not checked in this run. In `main.rs:3964`, `let free = smp.limit.is_none();`, and the speculative branches at `main.rs:3970`, `3975` and `3980` run only when `free` is true. The comment at `main.rs:3963` says every token is picked from logits when a logit_bias or grammar is present. Six speculative variants under grammar decoded at 48.7 to 49.2 tok/s against 49.5 for the baseline. The A/B figure from the bench brief (ngram-mod 80.8 vs 39 to 41 tok/s with schema) was NOT reproduced here.
2. **`--draft-model` only registers a candidate.** A "registered candidate" log line does not prove the draft model loaded or was used. The logs have no draft counters. Hypothesis; the source file was not read.
3. **Bimodal decode.** Confirmed as a pattern; cause unverified. The baseline run (Q-base, same command every time) gave a slow mode of 34.9 to 39.6 tok/s and a fast mode of 47.4 to 49.4 tok/s, a difference of 20 % to 30 %. A whole run stays in one mode: all 50 requests in BIM-1 to BIM-3 were in the slow band. Setting High priority and affinity 0xFF did not remove it: baseline (R-base) 46.75 vs 34.55 tok/s in the same run (-26 %), and R-tail1 53.92 vs 37.66 (-30 %). Telemetry showed the same SM clock (2505 MHz), no power cap and no thermal throttle, and system disk reads did not order the two modes. Measure several server starts, because each start may land in a different mode.
4. **The first configuration in a session prefills low at 4k.** Confirmed on the data; mechanism unverified. Baseline at 4096 tokens prefilled at 257 to 302 tok/s when it ran first, against 1194 to 1275 tok/s later in the session. The same pattern appears at 512 tokens. Rerun-session 6 experts at 4096 (278 tok/s, first) is affected too. Run a warm-up request, or discard the first configuration.
5. **Free RAM below 2 GB with a memory-mapped model larger than RAM causes thrash.** Confirmed as a correlation; mechanism unverified. In one run, free RAM fell to 31 MiB after the working set grew to about 24.8 GiB. One request then took 1249 s wall time: decode 1.5 tok/s for 1183 s, about 0.009 cores of CPU, disk reads up to 592 MB/s. Runs that stayed above 2 GB free were not affected. Keep at least 2 GB free before a long run. The free-RAM query used by the bench (system available-memory counter, 2048 MiB threshold) was not read in this run (unverified).
6. **RustingStrata is observed at BelowNormal priority.** Observed in the process table: the baseline bench process ran at BelowNormal with affinity 65535. The RustingStrata source sets no priority, so the value is inherited from the launcher. Inheritance: unverified. Processes launched from Claude Code, or from any BelowNormal parent, inherit BelowNormal. On hybrid Intel CPUs this may push threads to E-cores (unverified). Forcing High after start did not remove the bimodal slow mode (Gotcha 3). The recommended `start /high /affinity FF` is not tested.
7. **Context must exceed prompt plus output (HTTP 400).** In llama, a 2143-token request against a 2048-token slot returns HTTP 400. In RustingStrata, 16384-token runs returned HTTP 400 in one set (reason not captured). Use `--ctx` of at least prompt + output + margin. The commands above use `--ctx 4096` for about 2.2k prompts plus 140 outputs.
8. **`--tail-skip 1` helped in every paired run, but by 6 % to 34 %.** Paired same-session runs: +6.5 %, +32 %, and +34 % (three ABAB pairs); +15.3 % and +9.0 % (two pairs in the priority run, computed from the quoted decode values); +32 % and +17 % (two chain pairs). The effect is not a stable +9 % to +15 %. Mechanism unverified.
9. **Power plan and overlay.** The power plan is Balanced. The "Best performance" overlay could not be read (`powercfg /getoverlaypolicy` returned invalid parameters). Whether it matters: unverified.
10. **Performance-counter (PDH) paths are localized.** Bench notes reported PDH failures on a non-English Windows locale. Use the English counter names, or the WMI or nvidia-smi equivalents. Unverified here: the PDH code was not in this run's sources.
11. **`nvidia-smi` power limit shows [N/A].** `nvidia-smi --query-gpu power.limit` returns [N/A] on this driver. `nvidia-smi -q` shows the power limits.
12. **GPU clock step between days.** The GPU ran at 2505 MHz SM clock in most 2026-12-08 runs, against 2610 MHz on the earlier day (-4 %). That step explains at most about 4 points of the 10 % to 30 % decode gaps.

## Open questions

- **Conflicting numbers, not reconciled.** Three free-generation rows differ between the bench notes and the report, from the same CSV: N-base 45.25 tok/s (661.55 offers/h), N-suffix 61.99 tok/s (864.17 offers/h), and N-tail1-ngram 74.45 tok/s (932.81 offers/h). The tables above show both values where they differ. Single runs and the bimodal slow mode put the spread of each row at 30 % or more, so decode and offers/h are not reliable at the 10 % level for these rows.
- **Unverified causes:** bimodal decode (Gotcha 3); the session-to-session shift of about 10 % to 15 % over one day; the run-position prefill effect (Gotcha 4); inherited BelowNormal priority, the effect of High plus affinity, and E-core placement (Gotcha 6); dual-channel RAM and the 83.2 GB/s bandwidth figure; the mapping from `response_format` to `smp.limit` (Gotcha 1); `--draft-model` loading and use (Gotcha 2); the PDH locale failure (Gotcha 10).
- **Byte model vs measurement:** the expert-margin drop and the ~6.9 ms/token gap in llama decode are not explained by the model. Details are in the raw section below.
- Playbook follow-up, calibrate not tested: `rustingstrata calibrate --model m.gguf` (playbook 3.1). No run in this doc.

<details>
<summary>Raw measurement tables</summary>

### Hardware and software

| Item | Value |
|---|---|
| GPU | NVIDIA GeForce RTX 4060 Laptop, 8 GB, Ada Lovelace |
| GPU driver | 617.42, WDDM, CUDA UMD 13.4 |
| GPU power limit (default / max) | 60 W / 115 W |
| GPU clock under load | 2505 to 2610 MHz SM (2505 in most 2026-12-08 runs) |
| PCIe link under load | Gen 4, x8 (link state only) |
| CPU | 13th Gen Intel Core i5-13500H, 12 cores / 16 threads |
| System RAM | 32 GB DDR5, 2 x 16 GB, configured 5200 MT/s (dual channel: UNVERIFIED) |
| Power plan | Balanced; "Best performance" overlay: UNVERIFIED (query returned invalid parameters) |
| RustingStrata | 1.5.0 (phase 1 and 2, 2026-12-07 and 2026-12-08); 1.6.1 (later runs, 2026-12-08). Source checkout at tag v1.6.1 |
| llama.cpp reference | build 13035, commit 8e821c729, CUDA 13.5 |

Measured host bandwidth (from the bench notes, not re-measured for this doc):

- PCIe 4.0 x8 pinned host-to-device: 11.87 GB/s median (75.4 % of the 15.75 GB/s theoretical).
- VRAM read: 266.7 GB/s median (the 256 GB/s figure used in the model was an assumption, not a spec).
- System RAM copy (8 threads): 54.5 GB/s median (67.8 % of the 83.2 GB/s dual-channel figure, which is UNVERIFIED).

### General decode and prefill (RustingStrata 1.6.1)

Context lengths 512, 4096 and 16384 tokens. `eN` = N experts used per token (base = model default, 8). Rerun session, 2026-12-08 10:27 to 10:38, one run per row. Prefill at 4096 is low for the first configuration in a session (see Gotchas), so the 4096 prefill column is not comparable across rows.

| Config | Ctx | Decode tok/s | Δ decode vs base | Prefill tok/s | Expert hit % (median) | Free RAM min MiB |
|---|---:|---:|---:|---:|---:|---:|
| e6 | 512 | 36.04 | +6.1 % | 149.5 | 61.2 | 5807.5 |
| e7 | 512 | 35.17 | +3.5 % | 329.2 | 60.3 | 6600.8 |
| base | 512 | 33.97 | - | 322.6 | 58.1 | 7461.7 |
| e6 | 4096 | 33.95 | -2.2 % | 278.3 | 62.7 | 4526.7 |
| e7 | 4096 | 38.31 | +10.4 % | 972.2 | 65.9 | 4751.0 |
| base | 4096 | 34.70 | - | 1194.5 | 70.4 | 5828.0 |
| e6 | 16384 | 38.23 | +1.6 % | 1188.4 | 72.0 | 3314.3 |
| e7 | 16384 | 38.00 | +1.0 % | 1185.4 | 72.6 | 3785.0 |
| base | 16384 | 37.64 | - | 1174.0 | 73.7 | 4611.5 |

The earlier session the same morning (2026-12-08 04:24, same configs) gave base decode 37.41 / 39.61 / 42.13 tok/s at 512 / 4096 / 16384, so the whole day moved by about 10 % to 15 % between sessions. Cause of the session-to-session shift: UNVERIFIED.

### Perplexity and KL divergence per expert count (RustingStrata, 512-token chunks, 36 chunks)

| Config | PPL | Δ PPL vs base | KLD mean (nats) | Top-1 agree % |
|---|---:|---:|---:|---:|
| base | 4.9543 | - | - | - |
| e4 | 6.3857 | +28.9 % | 0.3694 | 76.56 |
| e5 | 5.6311 | +13.7 % | 0.2083 | 82.09 |
| e6 | 5.2251 | +5.5 % | 0.1150 | 86.49 |
| e7 | 5.0450 | +1.8 % | 0.0587 | 90.46 |
| e10 | 4.8573 | -2.0 % | 0.0570 | 91.28 |
| e12 | 4.8536 | -2.0 % | 0.0909 | 88.67 |
| e16 | 4.9587 | +0.1 % | 0.1555 | 85.08 |

Single text set, one run per row, no error bars.

### Workload: structured JSON extraction, with `response_format` json_schema (grammar-constrained)

| Config | Class | Offers/h | Field agree % | JSON valid % | Decode tok/s | VRAM peak MiB |
|---|---|---:|---:|---:|---:|---:|
| R-base (4 runs, same args) | SUSPECT | 577.9 to 735.8 | 98.48 | 100.0 | 34.6 to 49.5 | 7286 |
| R-tail1 (3 runs, same args) | CLEAN / SUSPECT | 612.4 to 807.5 | 98.11 | 100.0 | 37.7 to 57.9 | 7286 |
| R-e7 | CLEAN | 744.3 | 98.48 | 100.0 | 50.4 | 7286 |
| S-ngram-mod | SUSPECT | 730.4 | 98.11 | 100.0 | 49.0 | 7286 |
| S-suffix | SUSPECT | 731.2 | 98.11 | 100.0 | 49.2 | 7286 |
| S-ngram-map-k4v | SUSPECT | 731.3 | 98.11 | 100.0 | 49.1 | 7286 |
| S-mtp1 | REJECTED_RAM | 717.1 | 97.73 | 100.0 | 48.7 | 7318 |
| S-dflash | REJECTED_RAM | 712.8 | 97.73 | 100.0 | 48.8 | 7318 |
| S-ngram-mtp | REJECTED_RAM | 706.9 | 97.73 | 100.0 | 48.7 | 7318 |

With grammar, all spec variants (ngram-mod, suffix, ngram-map-k4v, mtp1, dflash, ngram-mtp) decode at 48.7 to 49.2 tok/s, flat against R-base at 49.5 in the same session. See Gotchas.

### Workload: free generation (no `response_format`, same prompts)

| Config | Class | Offers/h | Field agree % | JSON valid % | Decode tok/s | VRAM peak MiB |
|---|---|---:|---:|---:|---:|---:|
| N-tail1-ngram | CLEAN (spec) | 892.9 | 96.97 | 97.9 | 69.50 | 7159 |
| N-ngram-mod | CLEAN (spec) | 864.9 | 96.97 | 100.0 | 60.87 | 7780 |
| N-tail1 | CLEAN | 817.1 | 96.97 | 100.0 | 56.16 | 7762 |
| N-suffix | CLEAN | 804.2 | 98.48 | 100.0 | 55.14 | 7159 |
| N-mtp1 | CLEAN | 785.5 | 98.11 | 100.0 | 54.72 | 7804 |
| N-ngram-map-k4v | CLEAN | 773.8 | 97.73 | 100.0 | 51.01 | 7780 |
| N-base | SUSPECT | 578.6 | 96.97 | 100.0 | 34.03 | 7128 |

### llama.cpp: flags tried (build 13035)

Single runs. Decode median tok/s, delta vs baseline 32.46.

| Config | Decode | Δ | Field agree % | Status |
|---|---:|---:|---:|---|
| baseline | 32.46 | - | 98.10 | reference |
| M-experts5 (`expert_used_count=5`) | 39.90 | +22.9 % | 97.00 | SUSPECT (config change, no repeat) |
| M-experts6 | 37.64 | +16.0 % | 97.30 | SUSPECT (config change, no repeat) |
| M-experts8 | 34.16 | +5.2 % | 98.10 | CLEAN |
| C-t12 (`-t 12`) | 34.26 | +5.5 % | 98.10 | SUSPECT (no telemetry) |
| G-mib0-share0.5 | 33.71 | +3.9 % | 98.10 | CLEAN |
| F-b2048-ub2048 | 33.54 | +3.3 % | 98.50 | CLEAN |
| E-kv-f16 | 33.02 | +1.7 % | 98.10 | CLEAN |
| E-kv-q8_0 | 32.36 | -0.3 % | 98.50 | CLEAN |
| D-mlock (`-lm mlock`) | 32.28 | -0.6 % | - | SUSPECT (no telemetry, n=1) |
| B-cmoe | 30.21 | -6.9 % | 98.10 | SUSPECT (no telemetry) |
| K-ngram-mod | 26.54 | -18.2 % | 97.70 | SUSPECT; draft acceptance 20 % |
| H-dflash2, draft on CPU, n=3 / 5 / 7 | 21.76 / 17.53 / 13.40 | -33 / -46 / -59 % | - | SUSPECT (no telemetry); acceptance 34.9 / 23.8 / 16.7 % |

### Theory vs measurement (original wording)

- **Decode, byte model.** Model: decode = (dense + hit x expert bytes) / VRAM bandwidth + (1 - hit) x expert bytes / PCIe bandwidth, sequential. Prediction at 75.1 % hit: 40.7 tok/s. Measured on Q-base and R-base rows: 34.6 to 49.5 tok/s, ratio to prediction 0.85 to 1.22. The overlapped upper bound (75.7 tok/s) was never approached (measured 0.46 to 0.65 of it on base rows).
- **Expert-margin drop.** Model predicts +5.9 ms/token for hit 63.5 % and +16.1 ms/token for hit 43.4 %. Measured increases: +2.8 to +4.7 ms and +3.0 to +5.0 ms. Ratio 0.19 to 0.76. The model does not explain the margin effect. Cause UNVERIFIED.
- **Hit rate to decode.** Roughly 0.26 tok/s per percentage point between 13.7 % and 74 % hit (from the design notes; one point at 13.7 % and one at 74 %, measured on 1.5.0).
- **llama decode.** Byte model gives 41.95 tok/s, measured 32.5 tok/s (77.5 %). About 6.9 ms/token is unexplained. Per-kernel launch overhead is a candidate (eager 9.31 us, CUDA graph 0.88 us per kernel), not confirmed.
- **llama prefill.** Fixed cost about 0.84 s per request plus 2.07 ms/token gives a 483 tok/s asymptote; measured median 164 tok/s on the offers set. The per-micro-batch expert transfer hypothesis was rejected in that form.
- **RS prefill, warm.** 518 to 576 tok/s, about 69 % of a 750 tok/s PCIe ceiling. Streaming per chunk is consistent with the numbers but not measured. Cold prefill 46 to 74 tok/s is page-in, not measured on disk.

</details>
