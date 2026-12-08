# ngram-spec (ngram / suffix speculative decoding)

Status: ZMIERZONE free gen (RS 1.6.1, decode wzrost w serii N, niespójny z serią S/R). ODRZUCONE pod grammar: UNVERIFIED (brak pomiaru 1.6.1 z response_format; mechanizm z briefu).

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §8, §9, §11; `results/playbook3.out`.

## Flagi

- `--spec-type ngram-mod` (komenda N-ngram-mod nie podana wprost; nazwa wariantu z REPORT §11). Dozwolone wartości: src/ngram.rs:41-51: none, suffix, ngram-simple, ngram-map-k, ngram-map-k4v, ngram-mod, ngram-cache.
- Drafter ngram nie jest budowany przy `--parallel>1` (src/main.rs:883-885).
- Warianty w 1.6.1: N-ngram-mod, N-ngram-map-k4v, N-suffix (REPORT §11); S-ngram-mod, S-ngram-map-k4v, S-suffix (REPORT §8).
- Winner z spec: `--tail-skip 1 --spec-type ngram-mod` (REPORT §11).

## Wyniki (seria N, faza 5, bez response_format, REPORT §11)

Baza N-base: decode 34.03, oferty/h 578.62, field 96.97, klasa SUSPECT.

| konfiguracja | klasa | decode med | Δ decode vs N-base | oferty/h | Δ oferty/h | field % | json % | accept % |
|---|---|---|---|---|---|---|---|---|
| N-ngram-mod | CLEAN(spec) | 60.87 | +78.9% | 864.92 | +49.5% | 96.97 | 100.0 | 74.1 |
| N-ngram-map-k4v | CLEAN | 51.01 | +49.9% | 773.76 | +33.7% | 97.73 | 100.0 | 93.0 |
| N-suffix | CLEAN | 55.14 | +62.0% | 804.15 | +39.0% | 98.48 | 100.0 | 67.8 |

Brief: "free gen 60.87 vs 34.03 base" zgodne z tabelą. Klasa CLEAN bez "(spec)" dla N-suffix i N-ngram-map-k4v: wg REPORT klasa nie rozróżnia spec aktywnego. Brak pola spec-active w tej tabeli.

## Wyniki (seria S i R, strata3/strata4, REPORT §8, §9)

Baza R-base: decode 49.47, oferty/h 735.75, field 98.48.

| konfiguracja | klasa | decode | Δ decode vs R-base | oferty/h | field % |
|---|---|---|---|---|---|
| S-ngram-mod | SUSPECT | 48.99 | -1.0% | 730.41 | 98.11 |
| S-ngram-map-k4v | SUSPECT | 49.08 | -0.8% | 731.31 | 98.11 |
| S-suffix | SUSPECT | 49.22 | -0.5% | 731.20 | 98.11 |

W §9 REPORT: accept_rate zalogowany w 0 z 25 wierszy strata4. Aktywność spec w serii S/R NIEZMIERZONA. Seria N ma accept % w tabeli. Dwie serie dają sprzeczne wyniki (decode +50–79% w N, -1% w S); przyczyna nierozstrzygnięta.

## Pod grammar (response_format)

- Brief: response_format json_schema -> grammar -> spec wyłączony (main.rs:3964 `free = smp.limit.is_none()`, gałęzie main.rs:3970-3980). REPORT §11 oznacza to jako "NIE sprawdzone w tym runie, brak źródła RS". Kod nie czytany. UNVERIFIED.
- Brak pomiaru 1.6.1 z spec + response_format w źródłach. Status "ODRZUCONE pod grammar" nie ma pomiaru 1.6.1.

## Jakość

- N-ngram-map-k4v: field +0.76 vs N-base. N-ngram-mod: 0.00. Json 100 we wszystkich N-spec.
- N-tail1-ngram (spec + tail-skip) json 97.9 (playbook3.out), patrz tail-skip.md.

## Co mierzyć dalej

- Powtórka N-ngram-mod vs N-base w tym samym oknie czasowym, >= 5 przebiegów. Metryka: decode med/p10, accept %, expert hit %.
- Log accept_rate w każdym przebiegu spec (w S-series brak). Bez tego "spec aktywny" nie jest potwierdzony.
- Test z response_format (json_schema) i spec ON vs OFF. Metryka: czy spec faktycznie wyłączony (log), decode, json %.
