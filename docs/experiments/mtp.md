# mtp (multi-token prediction, draft MTP)

Status: ZMIERZONE (RS 1.6.1). Wyniki niespójne między seriami: N-mtp1 +60.8% decode, S/Q-mtp1 i Q-mtp2 w dół lub w szumie. Nowa seria P6/P7 (2026-12-09, 24 oferty, 1 przebieg na konfigurację): patrz „Wyniki P6/P7”.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §8, §10, §11.

## Flagi

- `--mtp 1` (N-mtp1 w §11 nazwa, komenda nie podana; P-mtp1 z komendy 1.5.0 pominięta).
- `--mtp 2` w 1.6.1: jedyny wiersz to Q-mtp2 (strata3, REPORT §8, §10). Brak S-mtp2 i S-mtp4 w 1.6.1 (były tylko w 1.5.0, wykluczone).
- `--parallel>1` wymusza MTP 0 (src/main.rs:1182-1185).
- Brief: "--mtp 2/4 flat". Ta część z 1.5.0 (wykluczone). UNVERIFIED.

## Wyniki P6/P7 (2026-12-09, RS 1.6.1)

Źródło: `results_strata6.csv` (P6-3cn, P6-1n, P6-3a, P6-3b; prompt stary), `results_strata7.csv` (P7-1, P7-2; prompt v8). Lokalny harness, 24 oferty, par1, `--tail-skip 1`, `--fast-cpu`, `--ctx 4096`, 1 przebieg na konfigurację. Szum ~±3 % (VERIFY.md:28).

Format: CSV nie zapisuje `response_format`. Wg VERIFY.md:26–27 bez formatu: P6-3a, P6-3cn, P6-1n. P6-3b: niezweryfikowane. P7: bez formatu (VERIFY.md:33).

| Przebieg | Konfiguracja | Decode med | p10 | Prefill med | s/zap | Pola % | Accept % |
|---|---|---:|---:|---:|---:|---:|---:|
| P6-3cn | bez spec (prompt stary) | 60.65 | 59.78 | 711.02 | 4.151 | 96.97 | – |
| P6-1n | ngram-mod (prompt stary) | 76.94 | 66.33 | 689.73 | 3.631 | 96.97 | 76.25 |
| P6-3a | `--mtp 1` (prompt stary) | 83.02 | 81.12 | 677.28 | 3.523 | 97.35 | 98.79 |
| P6-3b | `--mtp 2` (prompt stary) | 76.63 | 73.77 | 679.33 | 3.706 | 96.59 | 71.37 |
| P7-1 | `--mtp 1`, margin 512 (prompt v8) | 58.21 | 54.00 | 630.34 | 4.021 | 93.94 | 98.84 |
| P7-2 | `--mtp 1`, margin 1024 (prompt v8) | 57.30 | 54.14 | 659.88 | 3.878 | 94.32 | 98.77 |

- Prompt stary, bez formatu: `--mtp 1` vs bez spec +36.9 % decode (83.02 / 60.65), s/zap −15.1 % (3.523 / 4.151), accept 98.79 %.
- Prompt stary, bez formatu: ngram-mod vs bez spec +26.9 % decode (76.94 / 60.65). Ngram działa bez formatu.
- `--mtp 2` vs `--mtp 1`: −7.7 % decode (76.63 / 83.02), accept 71.37 %.
- Z formatem ngram-mod nie działa: P6-1 54.57 tok/s, bez spec z formatem P6-3c 56.76 tok/s (VERIFY.md:27; źródło: `main.rs:3963`, VERIFY.md:24).
- Prompt v8: accept 98.8 % (P7-1, P7-2), czyli accept da się obserwować. Spec-off na v8 niezmierzony, więc zysk MTP na v8 nieznany.
- Zastrzeżenie: 1 przebieg, 24 oferty. P6 i P7 różnią się promptem, nie porównywać bezpośrednio (VERIFY.md:38).

## Wyniki RS 1.6.1

Seria N (faza 5, REPORT §11), baza N-base decode 34.03, oferty/h 578.62:

| konfiguracja | klasa | decode med | Δ decode | oferty/h | Δ oferty/h | field % | json % | accept % | expert hit % |
|---|---|---|---|---|---|---|---|---|---|
| N-mtp1 | CLEAN | 54.72 | +60.8% | 785.53 | +35.8% | 98.11 | 100.0 | 98.7 | 73.1 |

Seria R/S (strata4, REPORT §8), baza R-base decode 49.47, oferty/h 735.75, field 98.48:

| konfiguracja | klasa | decode | Δ decode | oferty/h | field % |
|---|---|---|---|---|---|
| S-mtp1 | REJECTED_RAM (free 1537.8 MiB) | 48.73 | -1.5% | 717.10 | 97.73 |
| S-mtp1 | SUSPECT | 41.54 | -16.0% | 655.56 | 97.73 |

Seria Q (strata3, REPORT §8, §10), baza Q-base zakres 34.95–49.43 tok/s:

| konfiguracja | klasa | decode (przebiegi) | oferty/h (przebiegi) | field % |
|---|---|---|---|---|
| Q-mtp1 | SUSPECT | 39.39, 41.83 | 629.15, 619.26 | 97.73 |
| Q-mtp2 | SUSPECT | 42.71, 38.86 | 657.71, 622.25 | 98.48 |

Accept % w seriach R/S/Q: brak w tabeli §8 (REPORT §9: accept_rate zalogowany w 0 z 25 wierszy strata4). Tylko seria N podaje accept %.

## Wniosek

- Seria N: +60.8% decode, accept 98.7%. Nie potwierdzone w pozostałych seriach.
- Seria S/Q: decode w dół do -16% lub w szumie. Spec mógł być nieaktywny (brak accept w logu).
- Efekt MTP nierozstrzygnięty w 1.6.1. Status ZMIERZONE, ale bez stabilnego wyniku.
- P6 (prompt stary, bez formatu, 1 przebieg): `--mtp 1` 83.02 vs spec wyłączony 60.65 tok/s (+36.9 %), accept 98.79 %. Pojedynczy przebieg; OPEN.md „MTP single-stream recheck” nadal otwarte (wymaga ≥5 przebiegów).

## Zastrzeżenia

- Serie różnią się klasą (CLEAN vs SUSPECT vs REJECTED_RAM) i czasem uruchomienia. Porównanie między seriami tylko orientacyjne.
- Brak pomiaru MTP single-stream na Qwen4 w 1.6.1 (pozycja w OPEN.md).

## Co mierzyć dalej

- MTP ON vs OFF, >= 5 przebiegów każdy, w jednym oknie czasowym, z logiem accept. Metryka: decode med/p10, accept %, field %, json %.
- Sprawdzić `--mtp 2` i `--mtp 4` w 1.6.1 (brak wierszy w REPORT §8/§11 dla 1.6.1). `--mtp 2` zmierzone raz (P6-3b, −7.7 % vs mtp 1); `--mtp 4` nie.
- Spec-off vs ngram-mod vs mtp 1 na prompcie v8, par1 (VERIFY.md:37). Dziś tylko mtp 1 na v8.
