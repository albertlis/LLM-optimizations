# mtp (multi-token prediction, draft MTP)

Status: ZMIERZONE (RS 1.6.1). Wyniki niespójne między seriami: N-mtp1 +60.8% decode, S/Q-mtp1 i Q-mtp2 w dół lub w szumie.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §8, §10, §11.

## Flagi

- `--mtp 1` (N-mtp1 w §11 nazwa, komenda nie podana; P-mtp1 z komendy 1.5.0 pominięta).
- `--mtp 2` w 1.6.1: jedyny wiersz to Q-mtp2 (strata3, REPORT §8, §10). Brak S-mtp2 i S-mtp4 w 1.6.1 (były tylko w 1.5.0, wykluczone).
- `--parallel>1` wymusza MTP 0 (src/main.rs:1182-1185).
- Brief: "--mtp 2/4 flat". Ta część z 1.5.0 (wykluczone). UNVERIFIED.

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

## Zastrzeżenia

- Serie różnią się klasą (CLEAN vs SUSPECT vs REJECTED_RAM) i czasem uruchomienia. Porównanie między seriami tylko orientacyjne.
- Brak pomiaru MTP single-stream na Qwen4 w 1.6.1 (pozycja w OPEN.md).

## Co mierzyć dalej

- MTP ON vs OFF, >= 5 przebiegów każdy, w jednym oknie czasowym, z logiem accept. Metryka: decode med/p10, accept %, field %, json %.
- Sprawdzić `--mtp 2` i `--mtp 4` w 1.6.1 (brak wierszy w REPORT §8/§11 dla 1.6.1).
