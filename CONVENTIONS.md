# Conventions

## Layout
- `README.md` — playbook (theory, tiers 1-7) + 10-line results summary linking to `docs/results/`. No numbers that are not in a results file.
- `docs/results/<gpu>-<model>.md` — one file per hardware+model run set (e.g. `rtx4060-laptop-qwen4-35b.md`). Measured tables, gotchas, raw data.
- `docs/experiments/<method>.md` — one file per method/trick. Header: `Status: ZMIERZONE | NIEZMIERZONE | ODRZUCONE`, playbook section (e.g. `7.4`), numbers, source (`results file:line`).
- `docs/OPEN.md` — single list of unknowns / unmeasured claims. One line each, link to experiment file.
- `bench/` — publishable harness only. No private data, no absolute user paths.

## Naming
- Files/dirs: lowercase kebab-case, `.md`. Ex: `cache-aware-routing.md`.
- Experiment file name = method, not flag or date. Ex: `tail-skip.md`, not `tail-skip-6-v2.md`.
- Results file: `<gpu>-<variant>-<model>-<size>.md`. Ex: `rtx4060-laptop-qwen4-35b.md`.
- Bench scripts: `snake_case.py`, PowerShell `run_<what>.ps1`.
- Config labels in tables: keep bench IDs (`R-tail1`, `N-tail2-ngram`) verbatim; never rename.

## Vocabulary
- decode tok/s — primary speed metric — banned: "speed", "throughput" alone
- prefill tok/s — prompt processing rate — banned: "prompt speed"
- field agreement — % fields matching gold set — banned: "accuracy", "exact match" (exact = separate, info only)
- offers/h — illustrative only (poglądowo), never a ranking key
- tail-skip — RustingStrata `--tail-skip N` — banned: "SER"
- expert count — `expert_used_count` — banned: "top-k" in results
- ZMIERZONE / NIEZMIERZONE / ODRZUCONE — only status words for methods

## Banned names
`notes2`, `misc`, `tmp_*`, `new_*`, `old_*`, `final*`, `*_v2`, `results.md` without gpu/model.

## Where new things go
- New benchmark run on existing hw/model → append to its `docs/results/` file.
- New hw or model → new `docs/results/<gpu>-<model>.md`.
- New method/trick in playbook → `docs/experiments/<method>.md` with status NIEZMIERZONE + line in `docs/OPEN.md`.
- Method measured → update status + numbers + source in experiment file, remove from `OPEN.md`.
- Recommended command change → results file first, then README summary.
- Bench script → `bench/` only after path/data scrub.
