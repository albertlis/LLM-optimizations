# parallel (--parallel N, równoległe requesty)

Status: ZMIERZONE w RS 1.6.1 (2026-12-09, P6–P8, 24 oferty na przebieg, 1 przebieg na konfigurację). Par4 daje mniej sekund na zapytanie niż par1, ale mniej tok/s na slot. Par8/par16 przekraczają bramkę spill. Wyniki: sekcja „Wyniki RS 1.6.1”.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §2 (1.5.0, wykluczone), §3.

## Flagi

- `--parallel N` (N = 4, 8, 16 w 1.5.0: S-parallel4, P-par8, P-par16; wszystkie FAIL — poza zakresem 1.6.1).
- `--parallel>1` wymusza tail-skip 0 (src/main.rs:841-844). Drafter ngram i dflash budowane tylko przy `--parallel<=1` (src/main.rs:858, 883-885). MTP wymuszone 0 (src/main.rs:1183, komunikat „not supported together, decoding without MTP drafts”). Blokada MTP per slot: src/gpu_model.rs:1589 (`mtp.is_none()`). `STRATA_BATCH_MIN` domyślnie 16 dla MoE (src/main.rs:4467). Linie sprawdzone grepem w RS 1.6.1 w tym runie.

## Co jest w źródłach

- REPORT.md: P-par8 i P-par16 w 1.5.0 — FAIL "GPU shared delta >= 400 (spill)". S-parallel4 w 1.5.0 — FAIL "GPU shared memory 404.0 MiB >= 400 (spill)". Wykluczone (wersja 1.5.0).
- Brak wierszy `--parallel` w REPORT §8, §11 (RS 1.6.1).
- Brief (wcześniej UNVERIFIED): „~10 tok/s/request, ~40 agregat, prefill 300–620”. Zastąpione pomiarem P6–P8 (tabele niżej): par4 12.8–13.4 tok/s na slot, agregat 41.7–45.1, prefill mediana 554–574.
- `results/general_corpus.txt` opisuje `--parallel` na innym GPU (RTX 3060, nie nasz sprzęt). Poza zakresem, nie użyto liczb.
- `STRATA_BATCH_MIN` src/main.rs:4467, default 16 dla MoE (docs/USAGE.md:556) -> `--parallel 4` nigdy nie używa batched forward.

## Wyniki RS 1.6.1

Źródła: `results_strata6.csv` (P6, prompt stary, playbook4), `results_strata7.csv` (P7, prompt v8), `results_strata8.csv` (P8, prompt v8, bramka spill wyłączona). Lokalny harness, 24 oferty na przebieg, 1 przebieg na konfigurację. Szum ~±3 % (VERIFY.md:28). Wynik pojedynczy, nie ≥5 przebiegów.

- `response_format`: CSV go nie zapisuje. Wg VERIFY.md:26–27 bez formatu: P6-3a, P6-3cn, P6-1n; z formatem: P6-1, P6-3c. Reszta niezweryfikowana. Plan P6-4..P6-9 zakładał klienta z formatem (VERIFY.md:5): P6-4 vs P6-3a porównywać ostrożnie.
- Decode i prefill = mediany z CSV. Przy par>1 decode jest NA SLOT. „agg” = kolumna `agg_decode_tok_s` z CSV (definicja niezweryfikowana).
- Shared Δ = `shared_post − shared_pre` (MiB). Bramka spill = 400 MiB.

### P6 — prompt stary, playbook4

| Przebieg | Konfiguracja | Decode med | p10 | Prefill med | s/zap | agg (CSV) | Pola % | Shared Δ MiB | Status |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| P6-3cn | par1, bez spec | 60.65 | 59.78 | 711.02 | 4.151 | 38.04 | 96.97 | – | OK |
| P6-1n | par1, ngram-mod | 76.94 | 66.33 | 689.73 | 3.631 | 43.12 | 96.97 | – | OK |
| P6-3a | par1, `--mtp 1` | 83.02 | 81.12 | 677.28 | 3.523 | 44.46 | 97.35 | – | OK |
| P6-3b | par1, `--mtp 2` | 76.63 | 73.77 | 679.33 | 3.706 | 42.73 | 96.59 | – | OK |
| P6-4 | par4 | 13.44 (slot) | 11.45 | 574.24 | 3.488 | 44.75 | 98.11 | 393.5 | OK |
| P6-5 | par4 + `STRATA_BATCH_MIN=4` | 13.14 (slot) | 11.35 | 569.88 | 3.499 | 45.13 | 97.73 | 390.8 | OK, bez efektu |
| P6-6 | par16 | – | – | – | – | – | – | 1146.6 | FAIL spill |
| P6-7 | par16 + λ 0.2 | – | – | – | – | – | – | 1147.4 | FAIL spill |

### P7/P8 — prompt v8 (P7 bez formatu wg VERIFY.md:33; P8 format niezweryfikowany)

| Przebieg | Konfiguracja (ctx, margin) | Decode med | p10 | Prefill med | s/zap | agg (CSV) | Pola % | Shared Δ MiB | Status |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| P7-1 | par1, `--mtp 1` (ctx 4096, margin 512) | 58.21 | 54.00 | 630.34 | 4.021 | 32.27 | 93.94 | – | OK |
| P7-2 | par1, `--mtp 1` (ctx 4096, margin 1024) | 57.30 | 54.14 | 659.88 | 3.878 | 33.08 | 94.32 | – | OK |
| P7-3 | par4 (ctx 3072, margin 512) | 12.93 (slot) | 11.06 | 554.64 | 3.108 | 42.15 | 93.94 | 392.6 | OK |
| P8-5 | par4 (ctx 4096, margin 512) | 12.78 (slot) | 10.88 | 559.14 | 3.148 | 41.68 | 94.32 | 393.4 | OK |
| P7-6 | par8 (ctx 3072, margin 1536) | – | – | – | – | – | – | 644.6 | FAIL gate |
| P8-4 | par8 (ctx 3072, margin 1536) | 5.30 (slot) | 4.28 | 522.21 | 3.500 | 36.91 | 93.94 | 645.6 | gate wyłączona |
| P7-4 | par16 (ctx 3072, margin 2048) | – | – | – | – | – | – | 958.5 | FAIL gate |
| P7-5 | par16 (ctx 3072, margin 3072) | – | – | – | – | – | – | 518.7 | FAIL gate |
| P8-1 | par16 (ctx 3072, margin 3072) | 5.53 (slot) | 4.64 | 487.63 | 4.605 | 28.23 | 94.70 | 473.9 | gate wyłączona |
| P8-2 | par16 (ctx 3072, margin 2048) | 3.11 (slot) | 2.05 | 504.85 | 4.092 | 31.62 | 94.70 | 958.3 | gate wyłączona |
| P8-3 | par16 (ctx 3072, margin 1024) | 2.73 (slot) | 2.24 | 523.79 | 3.654 | 35.34 | 94.32 | 1146.3 | gate wyłączona |

### Wnioski

- Par4 vs par1 `--mtp 1`, prompt v8: 3.11–3.15 vs 3.88–4.02 s/zap, czyli −19 do −23 % s/zap. Par4 nie ma spec (wyłączony przy par>1), par1 ma mtp1.
- Par4 vs par1 `--mtp 1`, prompt stary: 3.488 vs 3.523 s/zap (−1.0 %), czyli równe. Par4 vs par1 bez spec: 3.488 vs 4.151 (−16.0 %).
- Par4 per slot 12.8–13.4 tok/s vs par1 58–83 tok/s. Sekundy na zapytanie mniejsze, bo sloty nakładają pracę.
- Par4 shared Δ 390.8–393.5 MiB przy bramce 400: zapas 7–9 MiB. Wynik tesny.
- Par8/par16: shared Δ 474–1147 MiB → spill, gate FAIL. Wyniki P8 bez bramki: par8 3.50, par16 3.65–4.61 s/zap, wszystkie gorsze niż par4 (3.15). Zastrzeżenie: niższy margin = więcej ekspertów w VRAM, ale też większy spill; oba czynniki zmieniają się razem, nie rozdzielone.
- Pola: prompt stary 97.35–98.11, prompt v8 93.94–94.70. Różnica to prompt + format + bramka dowodów, nie par (VERIFY.md:38). Porównywać tylko w obrębie serii.
- `STRATA_BATCH_MIN=4` przy par4: 13.14 vs 13.44 tok/s na slot, bez efektu (P6-5 vs P6-4).

### Dlaczego par4 mniej s/zapytanie mimo wolniejszego decode

- Przerwa klienta zmierzona: ~0.14 s/zapytanie, sloty zajęte 99 % (logi, `--parallel 4`, 925 zapytań; VERIFY.md:40). Szacunek ~0.9 s był błędny (VERIFY.md:40).
- Na zapytanie (mediana 13.4 s): decode ~11 s (127 tok, ~11 tok/s na slot), prefill ~2.3 s, ~2.5 s niewyjaśnione (VERIFY.md:40). 24 naprawy JSON (2.6 %).
- Hipoteza (niezweryfikowana): sloty nakładają prefill jednego zapytania na decode innych i dzielą jeden przebieg wag/ekspertów. Nie zmierzone.

## Wnioski (skrót)

Par4 zostaje jako najlepszy punkt na tym sprzęcie: najniższe s/zapytanie w serii v8 spośród konfiguracji bez spill. Mimo tego wszystkie wyniki to 1 przebieg; sprawdzić ≥5 przebiegów przed decyzją.

## Co mierzyć dalej

- Przyczyna ~2.5 s/zapytanie niewyjaśniona (VERIFY.md:40). Źródło: logi, nie CSV.
- Par8/par16 bez spill: wymaga zmiany ctx/KV/marginesu. Obecne wyniki P8 mają spill.
- MTP/dflash/ngram przy par>1: twarda blokada (src/gpu_model.rs:1589; src/main.rs:858, 883). Patch per slot: szacunek autora (ngram ~300–500 LOC, MTP ~800–1200 LOC, dflash +600–900; VERIFY.md:37), niezmierzony.
- Spekulacja na v8, par1: nospec vs ngram-mod vs mtp1 (VERIFY.md:37). Na v8 zmierzono dotąd tylko mtp1 (P7-1, P7-2).
- ≥5 przebiegów dla każdej konfiguracji (dziś 1 przebieg).

## Co mierzyć dalej

- `--parallel 1` vs `--parallel 4` na tej samej karcie, ten sam prompt set, >= 5 przebiegów. Metryka: decode per request (med, p10), agregat tok/s, prefill, VRAM peak, status shared memory (spill).
- Batched forward przy `--parallel 4`: nie używany (src/main.rs:4467, docs/USAGE.md:556). Pomiar 1.6.1 nadal brak.
