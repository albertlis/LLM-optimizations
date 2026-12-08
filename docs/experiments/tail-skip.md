# tail-skip

Status: ZMIERZONE (RS 1.6.1). Efekt dodatni w tabeli, ale rozrzut decode między przebiegami większy niż różnica do bazy (patrz "Zastrzeżenia").

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §8, §10, §11; `results/playbook3.out`.

## Flagi

- `--tail-skip 1` (komenda R-tail1 / winner, `results/REPORT.md` §8 i §11).
- Wariant z ngram: `--tail-skip 1 --spec-type ngram-mod` (`results/REPORT.md` §11, komenda winnera).
- Wartość N (2, 4, 6): w źródłach 1.6.1 wiersze N-tail2/4/6 istnieją, komendy nie podane.

## Wyniki (RS 1.6.1)

Decode med / p10 w tok/s. Oferty/h = wynik illustracyjny (na końcu). Jakość = field_agree_gold % (metryka główna) i json %.

| konfiguracja | źródło | decode med | decode p10 | prefill | field % | json % | oferty/h |
|---|---|---|---|---|---|---|---|
| R-base (ctx 4096, margin 512) | REPORT §8, §10 | 49.47 (strata4, 03:12) | brak pomiaru | brak pomiaru | 98.48 | 100.0 | 735.75 |
| R-tail1 | REPORT §8 | 57.89 (03:17) | brak pomiaru | brak pomiaru | 98.11 | 100.0 | 807.46 |
| R-tail1 (powtórka) | REPORT §8, §10 | 53.92 (16:56), 37.66 (17:21) | brak pomiaru | brak pomiaru | 98.11 | 100.0 | 789.54 / 612.43 |
| Q-tail-skip (strata3, 7 wierszy) | REPORT §8 | zakres 52.24–55.74 (§10) | brak pomiaru | brak pomiaru | 98.11 | 100.0 | 765.42–795.24 |
| N-tail1 (bez spec) | REPORT §11 | 56.16 | brak pomiaru | brak pomiaru | 96.97 | 100.0 | 817.12 |
| N-tail1-ngram | REPORT §11 | 78.93 | 66.23 (playbook3.out) | brak pomiaru | 96.97 | 97.9 | 948.22 |
| N-tail2-ngram | REPORT §11 | 71.02 | 58.71 (playbook3.out, dec_med 70.93) | brak pomiaru | 97.35 | 100.0 | 941.67 |
| N-tail4-ngram | REPORT §11 | 67.00 | brak pomiaru | brak pomiaru | 97.35 | 100.0 | 910.38 |
| N-tail6-ngram | REPORT §11 | 63.40 | brak pomiaru | brak pomiaru | 97.73 | 100.0 | 883.91 |

Uwaga: `prompt_med` z playbook3.out (720.54 dla N-tail1-ngram) to NIE prefill tok/s, nie wpisano do kolumny prefill.

Baza N-series: N-base decode 34.03, oferty/h 578.62, field 96.97, klasa SUSPECT (`results/REPORT.md` §11). Zmiany względem N-base:
- N-tail1 decode +65.0%, oferty/h +41.2%.
- N-tail1-ngram decode +131.9%, oferty/h +63.9% (`results/REPORT.md` §11, wartości z tabeli).

## Jakość

- N-tail1-ngram: field 96.97 (0.00 vs N-base), json 97.9. Json poniżej 100%.
- Tail-skip 2/4/6: field 97.35 / 97.35 / 97.73, json 100.0 (`results/REPORT.md` §11).
- R-tail1 field 98.11 (-0.37 pp vs R-base 98.48, `results/REPORT.md` §8).

## Zastrzeżenia

- N-base jest w klasie SUSPECT i bimodalny (`results/REPORT.md` §11). Różnice vs N-base są zawyżone przez tryb wolny.
- R-tail1 ma trzy przebiegi: 57.89, 53.92, 37.66 tok/s. Baza R-base w §10: 34.55–49.47 tok/s. Pojedynczy przebieg nie rozstrzyga.
- Brief podawał tail1 75.8 med (zakres 75.8–78.9) i tail6 67.9 (zakres 63.4–67.9). W źródłach 1.6.1 nie znaleziono 75.8 ani 67.9. Wartości źródłowe w tabeli powyżej.
- Komentarz "--parallel wyłącza tail-skip": `--parallel>1` wymusza tail-skip 0 (src/main.rs:840-844).

## Co mierzyć dalej

- Serie >= 5 przebiegów na wariant (N-tail1 vs N-tail1-ngram vs N-base) w tym samym oknie czasowym. Metryka: decode med i p10, field %, json %.
- Json < 100% przy tail1-ngram (97.9): sprawdzić liczbę próbek przy response_format.
