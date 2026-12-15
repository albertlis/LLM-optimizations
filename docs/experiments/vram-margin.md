# vram-margin (--vram-margin MB, margines VRAM)

Status: ZMIERZONE w RS 1.6.1 dla 1500 i 2500 MB (spadek hit i decode). Porównanie 512 vs 300 vs 1024 w 1.6.1: brak pomiaru.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §8, §10 (tabela "Pred vs zmierzone"), §10 "Anomalia margin (A6)".

## Flagi

- `--vram-margin 512` (baza R-base w 1.6.1, REPORT §7 komenda).
- `--vram-margin 1500`, `--vram-margin 2500`: warianty M-margin1500, M-margin2500 (REPORT §8).

## Wyniki RS 1.6.1 (strata4, strata3)

Baza R-base (margin 512): decode 49.47, expert hit 75.1%, oferty/h 735.75, VRAM 7286 MiB, field 98.48.

| konfiguracja | klasa | decode | Δ decode | expert hit % | oferty/h | field % | VRAM MiB | free RAM min MiB |
|---|---|---|---|---|---|---|---|---|
| M-margin1500 | REJECTED_RAM | 43.52 | -12.0% | 63.5 | 661.23 | 97.73 | 6294 | 1967.4 |
| M-margin1500 | SUSPECT | 40.88 / 40.50 | -17.4% / -18.1% | 63.5 | 648.16 / 647.12 | 97.73 | 6123 / 6783 | 2711.4 / 3711.4 |
| M-margin2500 | REJECTED_RAM | 43.07 | -12.9% | 43.4 | 655.24 | 97.73 | 5302 | 1799.0 |
| M-margin2500 | SUSPECT | 39.74–40.16 | -18.8% do -19.7% | 43.4 | 625.02–633.07 | 97.73 | 5131–5791 | 2534–3623 |

Wartości decode SUSPECT margin1500 z REPORT §8 (strata4): 40.50, 40.88 (jednoznacznie w tabeli §8 i §10). Pełna lista przebiegów w §10 "Pred vs zmierzone".

Uwaga: tabela §8 "M-margin1500 SUSPECT 648.16 / 6123" i "647.12 / 6783" to dwa różne przebiegi; decode 40.88 i 40.50 wg tabeli.

## Model vs pomiar (REPORT §10, anomalia A6)

- Model bajtów przewiduje spadek decode: margin1500 Δt pred +5.88 ms; zmierzony Δt +2.76 do +4.48 ms (zmierz./pred 0.47–0.76). margin2500 Δt pred +16.07 ms; zmierzony +3.00 do +4.95 ms (zmierz./pred 0.19–0.31).
- Model NIE tłumaczy spadku. Przyczyna UNVERIFIED (REPORT §10: "kandydaci NIEZMIERZONE").
- Szum: R-base 5 przebiegów, decode 34.55–49.47 tok/s (rozrzut 8.73 ms/tok). Pojedynczy przebieg nie rozstrzyga różnic < rozrzut.

## Wniosek

- Margin 1500 i 2500 w 1.6.1: mniej expert hit (-11.6 pp i -31.7 pp), niższy decode (-12% do -20%). Kierunek wyraźny, skala zależna od przebiegu.
- Margin 2500 obniża hit najbardziej; VRAM spada (do 5131 MiB), free RAM w REJECTED_RAM (1799 MiB).

## Brak pomiaru

- Porównanie 300 / 512 / 1024 w 1.6.1: brak pomiaru. Brief podawał "512 best, 1024 -1.4%" — te liczby są z RS 1.5.0 (S-vram512, S-vram1024, REPORT §2), poza zakresem.

## Co mierzyć dalej

- Margin 300, 512, 1024 w 1.6.1, >= 5 przebiegów każdy, ten sam okno czasowe. Metryka: decode med, expert hit %, VRAM peak, free RAM min, field %.
