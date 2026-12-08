# kv-cache-type (typ cache KV: turbo4 vs baseline)

Status: ODRZUCONE (RS 1.6.1). Wariant turbo4 w połączeniu z tail1 + ngram daje niższy oferty/h i decode niż wariant bez turbo4. Pomiar pojedynczy.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródło: `results/REPORT.md` §11 (faza 5, tabela).

## Flagi

- Wariant turbo4: `--kv turbo4` (flaga RS; komenda 1.6.1 w REPORT nie podana, znana z komendy 1.5.0 wykluczonej).
- Baza: `--kv q4` (komenda R-base / N-series, REPORT §7 i §8).

## Wyniki (RS 1.6.1, REPORT §11)

| konfiguracja | decode med | oferty/h | field % | json % | accept % | VRAM MiB | expert hit % |
|---|---|---|---|---|---|---|---|
| N-tail1-ngram (baza) | 78.93 | 948.22 | 96.97 | 97.9 | 74.8 | 7294 | 72.7 |
| N-tail1-ngram-turbo4 | 72.16 | 914.47 | 96.97 | 97.9 | 75.6 | 7294 | 72.6 |

Delta turbo4 vs baza (wyliczone z wartości tabeli): oferty/h 914.47/948.22 = -3.6%; decode 72.16/78.93 = -8.6%; field 0.00 pp; VRAM 0 MiB.

## Wniosek

- turbo4 nie daje zysku VRAM (7294 vs 7294) i traci decode i oferty/h.
- Pojedynczy przebieg. Rozrzut przebiegów N-series w §11 (N-base bimodalny) nie pozwala wykluczyć, że różnica to szum. Status ODRZUCONE na podstawie jednego przebiegu.

## Brak pomiaru

- turbo4 bez tail-skip / bez ngram w 1.6.1: brak pomiaru.
- q8_0 / f16 KV w 1.6.1: brak pomiaru.
- Wyniki turbo4 z 1.5.0 (REPORT §2) wykluczone z tego pliku wg zakresu briefu (tylko RS 1.6.1).
