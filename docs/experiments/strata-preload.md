# strata-preload (STRATA_PRELOAD=1, env)

Status: ODRZUCONE (RS 1.6.1). Wariant z preload ma niższe oferty/h w obu seriach z pomiarem (N: -4.4%; Q: obie pary niżej). Decode: N niżej (-4.1%), Q wyżej w obu parach — w szumie.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §8, §11.

## Flagi

- Env: `STRATA_PRELOAD=1` (komenda 1.5.0 w REPORT "Komendy RS" pokazuje `$env:STRATA_PRELOAD = 1`; komenda 1.6.1 nie podana).

## Wyniki RS 1.6.1

Seria N (REPORT §11):

| konfiguracja | decode med | Δ decode | oferty/h | Δ oferty/h | field % | json % | free RAM min MiB |
|---|---|---|---|---|---|---|---|
| N-tail1-ngram | 78.93 | - | 948.22 | - | 96.97 | 97.9 | 3386.9 |
| N-tail1-ngram-preload | 75.68 | -4.1% | 906.28 | -4.4% | 96.97 | 97.9 | 3349.1 |

Delta wyliczone z wartości tabeli.

Seria Q (strata3, REPORT §8, §10, klasa SUSPECT):

| konfiguracja | oferty/h | decode | field % |
|---|---|---|---|
| Q-e6 | 698.49 / 677.26 | 44.34 / 41.62 | 96.21 |
| Q-e6-preload | 681.41 / 657.15 | 46.36 / 43.03 | 96.21 |

Q-e6-preload wyższy decode w obu parach (44.34 -> 46.36, 41.62 -> 43.03), niższy oferty/h w obu parach (698.49 -> 681.41, 677.26 -> 657.15). Pary są z różnych przebiegów; różnice poniżej rozrzutu przebiegów (Q-base 34.95–49.43 tok/s).

## Wniosek

- Brak zysku z preload w 1.6.1. Serie N: -4.4% oferty/h, -4.1% decode. Serie Q: oferty/h niżej, decode wyżej, w szumie.
- Brief twierdził "skrócenie cold startu" jako motywację: w źródłach 1.6.1 nie ma pomiaru cold startu. Mechanizm page-in w REPORT (prefill_diagnosis.md) jest HIPOTEZĄ, nie zmierzoną.

## Brak pomiaru

- Czas cold startu (pierwszy request po starcie) z preload vs bez: brak pomiaru w 1.6.1.
- Pomiar dysku (page-in): brak w źródłach.

## Co mierzyć dalej

- Czas do pierwszego tokena przy zimnym starcie (z restartem serwera), preload ON vs OFF, >= 5 powtórzeń.
