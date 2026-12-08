# Qwen4-35B-A3B on a laptop RTX 4060 8 GB: results, winners and gotchas

Community run on a laptop, not on the reference machine. Model: Qwen4-35B-A3B UD-Q4_K_M (two GGUF shards, 32.8 GiB), which is larger than the 32 GB of system RAM, so the model is memory-mapped; expert weights not resident in VRAM are read over PCIe (byte model in the Theory section). Almost every number below comes from a single run per configuration. Repeated runs of the same configuration in the same day differed by up to about 30 % in decode speed (see Gotchas), so treat differences under roughly 10 % as noise.

Status labels used below:

- **CLEAN**: decode within 8 % of the reference for that day, no documented load on the machine, enough free RAM.
- **SUSPECT**: outside that band, or no repeat, or no telemetry.
- **REJECTED_RAM**: free system RAM below 2048 MiB at the time of the run.
- **CONFIRMED / UNVERIFIED**: for causes. UNVERIFIED means the mechanism was not measured.

## Hardware and software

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

## General decode and prefill (RustingStrata 1.6.1)

Context lengths 512, 4096 and 16384 tokens. `eN` = N experts used per token (the e-series sweeps `expert_used_count`; base = model default, 8). Rerun session, 2026-12-08 10:27 to 10:38, one run per row. Prefill at 4096 is low for the first configuration in a session (see Gotchas), so the 4096 prefill column is not comparable across rows.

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

## Workload: structured JSON extraction

Workload described generically: structured JSON extraction from short marketplace listings, about 2.2k-token prompts, about 140-token outputs, 48 requests, concurrency 1. Quality metric: field agreement with a hand-checked gold set of 24 offers (fraction of fields equal to gold). Exact match against the baseline is recorded for information only. Gate used in the bench: field agreement at least 97.48 % and JSON valid at least 95 %.

### With `response_format` json_schema (grammar-constrained)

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

### Without `response_format` (free generation, same prompts)

| Config | Class | Offers/h | Field agree % | JSON valid % | Decode tok/s | VRAM peak MiB |
|---|---|---:|---:|---:|---:|---:|
| N-tail1-ngram | CLEAN (spec) | 892.9 | 96.97 | 97.9 | 69.50 | 7159 |
| N-ngram-mod | CLEAN (spec) | 864.9 | 96.97 | 100.0 | 60.87 | 7780 |
| N-tail1 | CLEAN | 817.1 | 96.97 | 100.0 | 56.16 | 7762 |
| N-suffix | CLEAN | 804.2 | 98.48 | 100.0 | 55.14 | 7159 |
| N-mtp1 | CLEAN | 785.5 | 98.11 | 100.0 | 54.72 | 7804 |
| N-ngram-map-k4v | CLEAN | 773.8 | 97.73 | 100.0 | 51.01 | 7780 |
| N-base | SUSPECT | 578.6 | 96.97 | 100.0 | 34.03 | 7128 |

ngram-mod field gate: below the strict field gate (97.48 %), but see retry cost below: fastest option if ~97 % field agreement is acceptable. Field agreement 96.97 % is identical to N-base (no spec, no grammar). Speculative decoding verifies drafts against the target model, so it does not change the output; the drop vs grammar runs (98.11 %) comes from free-form generation without json_schema, not from ngram-mod. The ~1.5 pp gap to suffix (98.48 %) is a few fields on the gold set, single run, likely noise. A client-side retry only fixes invalid JSON (97.9 % valid), not wrong field values, so it will not lift field agreement. Choice: tail-skip 1 + ngram-mod (N-tail1-ngram) = fastest (932.81 offers/h, CSV) if ~97 % field agreement is acceptable; suffix = 864 offers/h, 98.48 % field, 100 % valid JSON. Retry cost: 932.81 offers/h is measured without retries. Pessimistically counting every retry as a full extra request: 2.1 % invalid -> 932.81/1.021 ≈ 914 offers/h; even 4 % -> ≈ 897 offers/h. Both still faster than suffix (864.17), so N-tail1-ngram + client-side JSON validation with 1 retry is the fastest option when ~97 % field agreement is acceptable.

Conflict, not reconciled: the bench notes list the same rows from the same CSV with different decode values for three rows: N-base 45.25 tok/s (661.55 offers/h), N-suffix 61.99 (864.17), N-tail1-ngram 74.45 (932.81). The table above uses the report values. Single runs, and the slow/fast mode described below, put the spread of each row at 30 % or more. Decode and offers/h are not reliable at the 10 % level for these rows.

## Winners and full command lines

Model path replaced with `<model.gguf>`. Binary names are kept as-is. The PowerShell wrappers and the torch PATH prefix used by the bench are omitted.

### RustingStrata, with `response_format` (best offers/h that passed the gate in its run, not confirmed stable)

Run R-tail1, 1.6.1: 807.5 offers/h at the first run, 789.5 and 612.4 at two later runs (see table above).

```
rustingstrata-windows-x86_64.exe --gpu --model <model.gguf> --ctx 4096 --think false --no-webui --kv q4 --threads 8 --vram-margin 512 --fast-cpu --tail-skip 1
```

### RustingStrata, without `response_format` (single run, 1.6.1)

Run N-tail1-ngram: 892.9 offers/h, field 96.97, JSON valid 97.9, decode 69.5 tok/s. Single run, not repeated in a clean session (see the conflict note above).

```
rustingstrata-windows-x86_64.exe --gpu --model <model.gguf> --ctx 4096 --think false --no-webui --kv q4 --threads 8 --vram-margin 512 --fast-cpu --tail-skip 1 --spec-type ngram-mod
```

### llama.cpp (decode proxy only, no offers/h)

Config M-experts6, build 13035: decode 37.64 tok/s (+16.0 % vs baseline 32.46), field agree 97.30 (baseline 98.10). The `expert_used_count` override changes the model's routing, so this is a quality trade and not a pure speed-up. Single run.

```
llama-server -m <model.gguf> -ngl 99 -c 8192 -b 2048 -ub 512 -t 8 --reasoning-format none -fa on --jinja -ncmoe 34 --override-kv qwen4exp.expert_used_count=int:6 --host 127.0.0.1 --port 8099
```

Baseline for comparison (same build, no override):

```
llama-server -m <model.gguf> -ngl 99 -c 8192 -b 2048 -ub 512 -t 8 --reasoning-format none -fa on --jinja -ncmoe 34 --host 127.0.0.1 --port 8099
```

`-ncmoe 34` sets how many MoE layers stay on the CPU (model block count 41); value taken from the bench's recorded best setting.

## llama.cpp: flags tried

Single runs, build 13035. Decode median tok/s, delta vs baseline 32.46.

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

## What did not help

Each row: flag, measured effect, and status of the explanation given.

| Flag / setting | Measured | Explanation status |
|---|---|---|
| RS `--mtp 2`, `--mtp 4` (1.5.0) | 51.19 / 51.78 tok/s vs base 51.72 (-1.0 % / +0.1 %) | Logs have no drafted/accepted counters; spec activity not observable. HYPOTHESIS |
| RS `--spec-type ngram-mod` on free generation | 69.5 tok/s (N-tail1-ngram, single run) vs 56.2 (N-tail1) | Gain only without grammar. See grammar gotcha |
| RS `--spec-type ngram-mod` / suffix / map-k4v under `response_format` | 48.99 to 49.22 tok/s vs R-base 49.47 | Flat. Acceptance not logged under grammar. HYPOTHESIS |
| RS `--draft-model` (dflash2) | 51.21 tok/s vs 51.72 (-1.0 %) | Log says "registered candidate", which does not prove load or use. Diagnosis quoted in bench notes; source file not read. HYPOTHESIS |
| RS `--chunk 512` | 55.16 tok/s (+6.7 %) but 1.5.0 phase 2 offers/h -12.2 % | Prefill drop mechanism not measured. HYPOTHESIS |
| RS `--parallel 4 / 8 / 16` | FAIL: GPU shared memory spill (404 MiB at 4; 620 to 745 MiB delta at 8 and 16) | Measured failure, gate 400 MiB |
| RS `--fixed-experts` | 36.49 tok/s (-30.2 %), expert hit 13.7 % | CONFIRMED that it is a placement effect (hit rate), not routing |
| RS `STRATA_PRELOAD=1` | 52.63 tok/s (+0.7 %), offers/h +5.7 % | Cold-start page-in theory; no disk measurement. HYPOTHESIS |
| RS arena / pin (`Q-arena-pin`) | 39.72 tok/s in the slow mode, same as base | No gain. Cause UNVERIFIED |
| RS prefill on CPU (`Q-prefill-cpu`) | 39.49 tok/s in the slow mode, same as base | No gain. Cause UNVERIFIED |
| RS `--vram-margin` 1024 / 1500 / 2500 | 1.5.0: 1024 gives -1.4 %. 1.6.1: margin 1500 / 2500 gave -2 % to -5 % in reruns, and up to -13 % in earlier single runs | Magnitude not reproduced. Margin rows also show lower VRAM (5131 to 6783 MiB vs 7286 at margin 512) and lower free RAM. UNVERIFIED |
| llama `--spec-type draft-dflash2` with draft on CPU (`--spec-draft-ngl 0`) | -33 % to -59 %, acceptance falls with n | Draft CPU cost hypothesis; no draft timing logged. HYPOTHESIS |
| llama `--spec-type draft-mtp` | FAIL to load: cudaMalloc 225.27 MiB out of memory on device 0 even with `--spec-draft-ngl 0`. With ngl 99 the MTP weights alone are 753.57 MiB | Measured startup failure |
| llama `-ub 2048` | 33.54 tok/s (+3.3 %), prefill 163 tok/s (base 166) | No prefill gain |
| llama `-np 4 -c 8192` | FAIL: request of 2143 tokens exceeds 2048-token slot context | Measured |
| llama `-lm mlock` | 32.28 tok/s vs 32.46 (-0.6 %), VRAM -197 MiB | No measurable effect at n=1 |
| llama `--moe-cache-mib` 2000 / 3200 | FAIL: cudaMalloc out of memory at load | Measured |

## Theory vs measurement

- **Decode, byte model.** Model: decode = (dense + hit x expert bytes) / VRAM bandwidth + (1 - hit) x expert bytes / PCIe bandwidth, sequential. Prediction at 75.1 % hit: 40.7 tok/s. Measured on Q-base and R-base rows: 34.6 to 49.5 tok/s, ratio to prediction 0.85 to 1.22. The overlapped upper bound (75.7 tok/s) was never approached (measured 0.46 to 0.65 of it on base rows).
- **Expert-margin drop.** Model predicts +5.9 ms/token for hit 63.5 % and +16.1 ms/token for hit 43.4 %. Measured increases: +2.8 to +4.7 ms and +3.0 to +5.0 ms. Ratio 0.19 to 0.76. The model does not explain the margin effect. Cause UNVERIFIED.
- **Hit rate to decode.** Roughly 0.26 tok/s per percentage point between 13.7 % and 74 % hit (from the design notes; one point at 13.7 % and one at 74 %, measured on 1.5.0).
- **llama decode.** Byte model gives 41.95 tok/s, measured 32.5 tok/s (77.5 %). About 6.9 ms/token is unexplained. Per-kernel launch overhead is a candidate (eager 9.31 us, CUDA graph 0.88 us per kernel), not confirmed.
- **llama prefill.** Fixed cost about 0.84 s per request plus 2.07 ms/token gives a 483 tok/s asymptote; measured median 164 tok/s on the offers set. The per-micro-batch expert transfer hypothesis was rejected in that form.
- **RS prefill, warm.** 518 to 576 tok/s, about 69 % of a 750 tok/s PCIe ceiling. Streaming per chunk is consistent with the numbers but not measured. Cold prefill 46 to 74 tok/s is page-in, not measured on disk.

## Gotchas

1. **`response_format` / json_schema disables speculative decoding (CONFIRMED in source; mapping from request to flag NOT checked in this run).** In `src/main.rs:3964`, `let free = smp.limit.is_none();` and the speculative branches at `main.rs:3970`, `3975` and `3980` are taken only when `free` is true. The comment at `main.rs:3963` says every token is picked from logits when a logit_bias or grammar is present. Measured effect: with grammar, six spec variants decode 48.7 to 49.2 tok/s against 49.5 for base (table above). The A/B figure in the bench brief (ngram-mod 80.8 vs 39 to 41 tok/s with schema) was NOT reproduced here. Use free generation or accept no spec gain under grammar.
2. **`--draft-model` only registers a candidate.** The bench diagnosis says a "registered candidate" log line does not prove the draft model loaded or was used. No draft counters in logs. HYPOTHESIS, source file not read.
3. **Bimodal decode, same args, same machine (CONFIRMED as pattern, cause UNVERIFIED).** Q-base (same command every time) gave a slow mode of 34.9 to 39.6 tok/s and a fast mode of 47.4 to 49.4 tok/s, a difference of 20 % to 30 %. A whole run stays in one mode (all 50 requests in BIM-1 to BIM-3 were in the slow band). Setting High priority and affinity 0xFF did not remove it: R-base 46.75 vs 34.55 tok/s in the same run (-26 %), R-tail1 53.92 vs 37.66 (-30 %). Telemetry showed the same SM clock (2505 MHz), no power cap, no thermal throttle, and system disk-read did not order the two modes. Measure several server starts, not one. Each start may land in a different mode.
4. **First configuration in a session shows low 4k prefill (run-position effect, CONFIRMED on the data, mechanism UNVERIFIED).** Base at 4096 tokens prefilled at 257 to 302 tok/s when it ran first, against 1194 to 1275 tok/s when later in the session. The same pattern appears at 512 tokens. Rerun-session e6 at 4096 (278 tok/s, first) is affected too. Run a warm-up request, or discard the first configuration.
5. **Free RAM below 2 GB with a memory-mapped model larger than RAM causes a thrash (CONFIRMED as correlation, mechanism UNVERIFIED).** In one run, free RAM fell to 31 MiB after the working set grew to about 24.8 GiB. A request then took 1249 s wall (decode 1.5 tok/s for 1183 s, about 0.009 cores of CPU, disk reads up to 592 MB/s). Runs that stayed above 2 GB free were not affected. Keep at least 2 GB free before a long run, and do not run two heavy disk jobs at once.
6. **RustingStrata default process priority observed as BelowNormal (observed in the process table; source sets no priority).** The baseline bench process ran at BelowNormal with affinity 65535. A grep of the RustingStrata source for priority calls found none, so the value is inherited from the launcher. Inheritance: UNVERIFIED. Recommended setting, not tested: `start /high /affinity FF`, with syntax not run.
    Processes launched from Claude Code, or from any BelowNormal parent, inherit BelowNormal priority. On hybrid Intel CPUs this may push threads to E-cores (UNVERIFIED). Forcing High after start did not remove the bimodal slow mode in our runs (item 3); the cause is still unknown.
7. **Context must exceed prompt plus output (HTTP 400).** llama: a 2143-token request against a 2048-token slot returns HTTP 400. RS: 16384-token runs returned HTTP 400 in one set (results_general run, reason not captured). Use `--ctx` of at least prompt + output + margin. The workload commands above use `--ctx 4096` for about 2.2k prompts plus 140 outputs.
8. **`--tail-skip 1` gives a positive gain in every paired run, size 6 % to 34 %.** Paired same-session runs: +6.5 %, +32 %, +34 % (three ABAB pairs); +15.3 % and +9.0 % (two pairs in the priority run, computed from the quoted decode values); +32 % and +17 % (two chain pairs). The effect is not a stable +9 % to +15 %. Mechanism UNVERIFIED.
9. **Power plan and overlay.** The power plan is Balanced. The "Best performance" overlay could not be read (`powercfg /getoverlaypolicy` returned invalid parameters). Whether it matters: UNVERIFIED.

## Windows tips (not specific to any agent or tool)

- Performance-counter libraries (PDH) reported failures on a non-English Windows locale in the bench notes. The counter paths are localized. Use the English counter names or the WMI / nvidia-smi equivalents. UNVERIFIED: the bench sources for this run did not include the PDH code, so the failure was not reproduced here.
- nvidia-smi `--query-gpu power.limit` returns [N/A] on this driver; `nvidia-smi -q` shows the power limits.
- The GPU ran at 2505 MHz SM clock in most 2026-12-08 runs against 2610 MHz on the earlier day. That clock step (-4 %) explains at most about 4 points of the 10 % to 30 % decode gaps.
- Free RAM is the gate that matters here. The bench used a system available-memory counter with a 2048 MiB threshold; the exact query was not read in this run (UNVERIFIED).

## Unverified items (summary)

- Cause of bimodal decode (item 3) and of the session-to-session shift (general table).
- Cause of run-position prefill effect (item 4).
- RustingStrata inherited priority BelowNormal and the effect of High plus affinity (item 6). E-core placement on hybrid CPUs under BelowNormal: UNVERIFIED.
- Dual-channel RAM and the 83.2 GB/s bandwidth figure.
- Mapping from `response_format` to `smp.limit` in the request path (item 1).
- `--draft-model` loading and use (item 2).
- PDH locale failure (Windows tips).
- N-base, N-suffix, N-tail1-ngram decode conflict (workload table note).
