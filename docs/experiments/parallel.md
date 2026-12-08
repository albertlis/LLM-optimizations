# parallel (--parallel N, równoległe requesty)

Status: NIEZMIERZONE w RS 1.6.1 na tym sprzęcie. Status ODRZUCONE z briefu (tok/s) nie ma źródła pomiaru w 1.6.1; UNVERIFIED.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §2 (1.5.0, wykluczone), §3.

## Flagi

- `--parallel N` (N = 4, 8, 16 w 1.5.0: S-parallel4, P-par8, P-par16; wszystkie FAIL — poza zakresem 1.6.1).
- `--parallel>1` wymusza tail-skip 0 (src/main.rs:840-844). Drafter ngram budowany tylko przy `--parallel<=1` (src/main.rs:883-885, bez komunikatu). MTP wymuszone 0 (src/main.rs:1182-1185).

## Co jest w źródłach

- REPORT.md: P-par8 i P-par16 w 1.5.0 — FAIL "GPU shared delta >= 400 (spill)". S-parallel4 w 1.5.0 — FAIL "GPU shared memory 404.0 MiB >= 400 (spill)". Wykluczone (wersja 1.5.0).
- Brak wierszy `--parallel` w REPORT §8, §11 (RS 1.6.1).
- Brief: "measured 4 streams ~10 tok/s/request ~40 aggregate, prefill 300–620 vs 1-stream ~63–79". Ten pomiar NIE występuje w REPORT.md, playbook3.out ani cache_aware_routing.md. Nie wpisano jako wynik. UNVERIFIED.
- `results/general_corpus.txt` opisuje `--parallel` na innym GPU (RTX 3060, nie nasz sprzęt). Poza zakresem, nie użyto liczb.
- `STRATA_BATCH_MIN` src/main.rs:4467, default 16 dla MoE (docs/USAGE.md:556) -> `--parallel 4` nigdy nie używa batched forward.

## Wyniki RS 1.6.1

Brak pomiaru.

## Co mierzyć dalej

- `--parallel 1` vs `--parallel 4` na tej samej karcie, ten sam prompt set, >= 5 przebiegów. Metryka: decode per request (med, p10), agregat tok/s, prefill, VRAM peak, status shared memory (spill).
- Batched forward przy `--parallel 4`: nie używany (src/main.rs:4467, docs/USAGE.md:556). Pomiar 1.6.1 nadal brak.
