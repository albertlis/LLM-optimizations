# LLM inference on an 8 GB laptop GPU: Qwen4-35B-A3B

## Purpose

Measurements and run recipes for serving **Qwen4-35B-A3B** (hybrid MoE, 256 experts per layer, top-8 routing) on a laptop **RTX 4060 8 GB, 32 GB RAM**, with a structured-extraction workload (JSON / schema-constrained output, offers with about 2.2k-token prompts).

Current engine: **Basalt ada.6**. The earlier engine, **RustingStrata (RS) 1.6.1**, is kept as history (see [RustingStrata (historical)](#rustingstrata-historical-161)).

Measurement caveat: most numbers are single runs or 4 starts per configuration. Differences under about 2 % are not resolved. The same configuration can move between server starts.

## Current recommendation (2026-12-14)

Engine: Basalt ada.6 (`basalt.exe`), model pack `Qwen4-35B-A3B-NVFP4.basalt`.

```bat
set PATH=<python-env>\Lib\site-packages\torch\lib;%PATH%
basalt.exe serve C:\llm-bench\models\basalt\Qwen4-35B-A3B-NVFP4.basalt --gpu 0 --kv nvfp4 --max-context 131072 --reasoning-effort none
```

- `PATH` must contain the `torch\lib` directory. Without it `cublasLt64_13.dll` is not found. Source: [docs/results/rtx4060-laptop-qwen4-35b-basalt-vs-rs182.md](docs/results/rtx4060-laptop-qwen4-35b-basalt-vs-rs182.md) section 1.
- Optional `--vram-reserve-mib 256`: decode +6.6 % (code), +8.6 % (JSON), +6.9 % (offers), -0.6 % (prose). The server may log `only N MiB of VRAM free, requests may stall` (seen at 169 to 236 MiB free). Use only if you accept that stall risk.
- No `--port` in the command above, so the server listens on the Basalt default, `8080`. Our older runs used `--port 8091`.
- `--kv nvfp4` was chosen to leave context headroom for OpenCode.

## Endpoint (Basalt server)

Reference: Basalt docs `docs/running.md` and `docs/configuration/index.md` in the Basalt install (`C:\llm-bench\src\basalt-ada\v0.7.2-ada.6\basalt-v0.7.2-ada.6-windows-x64\docs\`). Line numbers below refer to those files.

- **Base URL:** `http://127.0.0.1:8080` (default).
  - Host default `127.0.0.1` (`configuration/index.md:61`).
  - Port default `8080` (`configuration/index.md:62`). Set with `--port N` on the command line (server options use `--name value`, `configuration/index.md:19`), or with `"port"` in a JSON config (`configuration/index.md:27`).
- **Network access:** `--host 0.0.0.0` serves the LAN. Only use it together with `--api-key` (`configuration/index.md:61`, `:63`).
- **API key:** when set, `/v1/*` requires `Authorization: Bearer <key>` or `x-api-key` (`configuration/index.md:63`).
- **OpenAI-compatible routes:**
  - `POST /v1/chat/completions` (`configuration/sampling.md:92`)
  - `POST /v1/completions` (`configuration/sampling.md:130`)
  - `GET /v1/models` (`configuration/models.md:43`)
  - OpenAI chat is the input format named in `running.md:327`. Anthropic `/v1/messages` and `/v1/responses` also exist (`configuration/sampling.md:92`).
- **Status and health:**
  - `GET /health` (`running.md:7`, `configuration/index.md:77`). Use `--health-loading 503` for a proxy that treats any 200 as ready.
  - `GET /v1/status` (`running.md:228`, `:239`).
  - `GET /metrics`, `GET /slots`, `GET /api/logs` (`running.md:120`).
- **Control routes** (need `Content-Type: application/json`, `running.md:258-259`):
  - `POST /v1/trim` (`running.md:242-244`): gives RAM back without reload.
  - `POST /v1/trace` (`running.md:256-258`): needs `--trace-ring`.
  - `POST /v1/vram` (`running.md:232-234`): needs `--vram-elastic`, which the config table lists as Flash-Next only (`configuration/index.md:134`).
  - `POST /v1/answer_now` (`configuration/sampling.md:89`).
- **Session affinity (OpenCode):** send `X-Session-Id` (OpenCode) or `x-session-affinity` (`running.md:58`). The full header list is `x-llm-flow-id`, `x-claude-code-session-id`, `x-session-id`, `x-session-affinity`, `x-grok-conv-id`, `x-grok-session-id`, then body `session_id`. The first one set wins (`running.md:54-56`). Requests without one pick a slot by longest shared prefix (`running.md:57`). Affinity matters only with several slots: the default is one request at a time unless `--max-running N` is set (`running.md:12`).

Example:

```bat
curl http://127.0.0.1:8080/v1/status
```

## Results (Qwen4-35B-A3B, Basalt ada.6)

Source: [docs/results/rtx4060-laptop-qwen4-35b-basalt-vs-rs182.md](docs/results/rtx4060-laptop-qwen4-35b-basalt-vs-rs182.md), section 3 (V4: 4 starts per configuration, concurrency 1, decode pooled over starts). Prefill and TTFT are medians over offers. Decode and prefill are reported separately.

| Configuration | Decode tok/s: code | JSON | offers | prose | Prefill tok/s (offers, median) | TTFT s (offers, median) |
|---|---:|---:|---:|---:|---:|---:|
| default (`--kv int8`) | 103.90 | 160.15 | 163.37 | 94.10 | 2106.00 | 1.125 |
| `--kv nvfp4` (recommended) | 104.93 | 163.18 | 164.37 | 94.71 | 2041.50 | 1.160 |
| `--vram-reserve-mib 256` | 110.79 | 173.91 | 174.70 | 93.55 | 2186.00 | 1.087 |

- Field agreement (s1 only, 24 offers): `nvfp4` 95.1 %, default 95.8 %, reserve 256 94.7 %. Valid JSON 96/96 in all three. This is below the 97.48 % gate from the RS-era playbook; the report does not evaluate against that gate.
- Context: max 131072 tokens. Prompt + `max_tokens` must be at most 131072, otherwise HTTP 400 (report, TL;DR).
- KV size at full context: fp16 2.8 GiB, int8 1.5 GiB, nvfp4 1.0 GiB (report, TL;DR).
- Depth (n=1 per depth, `nvfp4`): decode 80.21 tok/s at about 8k nominal context, 72.72 tok/s at 96k nominal (report, TL;DR).
- RS 1.8.2 was not measured in the 2026-12-14 run. Older 2026-12-11 comparison is in the same report.

## 🖥️ OTHER HARDWARE

- [Tesla V100 (SM70) — vLLM/ReVolta MoE serving](V100-vLLM-ReVolta.md)

## Documentation map

### Current

- [docs/results/rtx4060-laptop-qwen4-35b-basalt-vs-rs182.md](docs/results/rtx4060-laptop-qwen4-35b-basalt-vs-rs182.md): Basalt ada.6 vs RS 1.8.2 report, 2026-12-14. Source for all numbers above.
- [docs/OPEN.md](docs/OPEN.md): methods not yet measured, with what to measure next.
- [CONVENTIONS.md](CONVENTIONS.md): repo layout, naming and where new files go.

### History: RustingStrata 1.6.1

- [docs/results/rtx4060-laptop-qwen4-35b.md](docs/results/rtx4060-laptop-qwen4-35b.md): full RS 1.6.1 results, winners, gotchas.
- Experiment pages (RS 1.6.1 method and results, one per topic):
  - [docs/experiments/tail-skip.md](docs/experiments/tail-skip.md)
  - [docs/experiments/ngram-spec.md](docs/experiments/ngram-spec.md)
  - [docs/experiments/mtp.md](docs/experiments/mtp.md)
  - [docs/experiments/vram-margin.md](docs/experiments/vram-margin.md)
  - [docs/experiments/kv-cache-type.md](docs/experiments/kv-cache-type.md)
  - [docs/experiments/expert-count.md](docs/experiments/expert-count.md)
  - [docs/experiments/parallel.md](docs/experiments/parallel.md)
  - [docs/experiments/chunk.md](docs/experiments/chunk.md)
  - [docs/experiments/prompt-sorting.md](docs/experiments/prompt-sorting.md)
  - [docs/experiments/strata-preload.md](docs/experiments/strata-preload.md)
  - [docs/experiments/cache-aware-routing.md](docs/experiments/cache-aware-routing.md)

## RustingStrata (historical, 1.6.1)

**Historical. Not the current recommendation.** Kept for method and comparison. Full detail: [docs/results/rtx4060-laptop-qwen4-35b.md](docs/results/rtx4060-laptop-qwen4-35b.md).

Measured recommended run for schema-constrained JSON (`response_format`):

```bat
rustingstrata-windows-x86_64.exe --gpu --model <model.gguf> --ctx 4096 --think false --no-webui --kv q4 --threads 8 --vram-margin 512 --fast-cpu --tail-skip 1
```

- Schema-constrained, `--tail-skip 1`: decode 53.92 tok/s median (3 runs, 37.66 to 57.89), field agreement 98.11 %, valid JSON 100 %. This passes the RS-era gate.
- Free generation with `--spec-type ngram-mod` and `--tail-skip 1`: decode 75.8 tok/s median, but field agreement 96.97 % fails the gate.
- Under a JSON schema, grammar disables speculative decoding: all variants decode flat at about 49 tok/s.
- Parallel slots (`--parallel 4/8/16`) failed on GPU shared-memory spill in 1.6.1.
