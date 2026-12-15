# prompt-sorting (sortowanie ofert przed promptem)

Status: ODRZUCONE (RS 1.6.1). Sortowanie po tytule obniża field_agree o 3.79 pp, zysk decode i oferty/h poniżej rozrzutu przebiegów.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §11; `results/playbook3.out`.

## Flagi

- `--sort-offers title` (w źródle 1.6.1 nazwa wariantu N-tail1-ngram-sorted; flaga z komendy 1.5.0 "P-sorted" w REPORT "Komendy RS" — komenda 1.6.1 nie podana, UNVERIFIED w 1.6.1).
- Wariant: `--tail-skip 1 --spec-type ngram-mod` + sortowanie (REPORT §11, playbook3.out).

## Wyniki RS 1.6.1

| konfiguracja | decode med | decode p10 | Δ decode | oferty/h | Δ oferty/h | field % | Δ field pp | json % |
|---|---|---|---|---|---|---|---|---|
| N-tail1-ngram | 78.93 | 66.23 | - | 948.22 | - | 96.97 | - | 97.9 |
| N-tail1-ngram-sorted | 74.79 | 65.63 | -5.2% | 939.67 | -0.9% | 93.18 | -3.79 | 97.9 |

Delta wyliczone z wartości tabeli. p10 z playbook3.out (run 18:26).

## Wniosek

- Field spadł o 3.79 pp (96.97 -> 93.18). Największy spadek jakości z wariantów N-series.
- Decode -5.2% i oferty/h -0.9% — niżej niż baseline, przy jednym przebiegu każdego.
- Sortowanie nie daje zysku w 1.6.1.

## Brak pomiaru

- Sortowanie inne niż po tytule (np. po długości): brak pomiaru.
- Powtórka z >= 5 przebiegami: brak.
