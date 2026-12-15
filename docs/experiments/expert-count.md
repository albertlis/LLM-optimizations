# expert-count (liczba aktywnych ekspertów, top-k)

Status: ZMIERZONE (RS 1.6.1). Kompromis: mniej ekspertów = szybszy decode, gorsza jakość (PPL rośnie poniżej e7). Wynik zależy od ctx i od przebiegu.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §7 (tabele speed i PPL), §8 (R-e7, Q-e6), §10; `results/results_general3.csv` (przez REPORT §7).

## Mechanizm i flagi

- Liczba ekspertów zmieniana przez osobny plik GGUF per wariant: katalogi `qwen4-eN` (komendy RS 1.5.0 w `results/REPORT.md` "Komendy RS", np. e7). Komenda 1.6.1 dla wariantów e-N nie jest podana w REPORT.md.
- Wariant w 1.6.1: nazwa `e6`, `e7` (liczba = top-k). Dla e4, e5, e10, e12, e16: tylko PPL (§7).

## Speed (RS 1.6.1, results_general3.csv, rerun 10:27–10:38, REPORT §7 druga tabela)

| ctx | konfiguracja | decode tok/s | Δ decode vs base | prefill tok/s | expert hit med % |
|---|---|---|---|---|---|
| 512 | base | 33.97 | - | 322.6 | 58.1 |
| 512 | e6 | 36.04 | +6.1% | 149.5 | 61.2 |
| 512 | e7 | 35.17 | +3.5% | 329.2 | 60.3 |
| 4096 | base | 34.70 | - | 1194.5 | 70.4 |
| 4096 | e6 | 33.95 | -2.2% | 278.3 | 62.7 |
| 4096 | e7 | 38.31 | +10.4% | 972.2 | 65.9 |
| 16384 | base | 37.64 | - | 1174.0 | 73.7 |
| 16384 | e6 | 38.23 | +1.6% | 1188.4 | 72.0 |
| 16384 | e7 | 38.00 | +1.0% | 1185.4 | 72.6 |

Pierwsza tabela §7 (inny przebieg, ten sam plik CSV): base 512 = 32.25, e7 512 = 35.17 (+9.1%), e6 512 = 31.41 (-2.6%); base 4096 = 35.60, e7 4096 = 38.31 (+7.6%), e6 4096 = 37.66 (+5.8%); base 16384 = 36.77, e6 16384 = 44.01 (+19.7%), e7 16384 = 38.00 (+3.3%). Te same wartości e7 i e6 wpadają w inne delta, bo base zmienia się między przebiegami (32.25 vs 33.97 przy ctx 512). Szum >= 5%.

## Quality (PPL, 512 tok, 36 chunków, REPORT §7 trzecia tabela, timestamp 2026-12-07T19:58:06)

| konfiguracja | PPL | Δ PPL vs base | KLD mean | top1 agree % |
|---|---|---|---|---|
| base | 4.9543 | - | - | - |
| e4 | 6.3857 | +28.9% | 0.3694 | 76.56 |
| e5 | 5.6311 | +13.7% | 0.2083 | 82.09 |
| e6 | 5.2251 | +5.5% | 0.1150 | 86.49 |
| e7 | 5.0450 | +1.8% | 0.0587 | 90.46 |
| e10 | 4.8573 | -2.0% | 0.0570 | 91.28 |
| e12 | 4.8536 | -2.0% | 0.0909 | 88.67 |
| e16 | 4.9587 | +0.1% | 0.1555 | 85.08 |

Uwaga: PPL e10 i e12 niższe niż base. Nie interpretować jako poprawę bez powtórki (przebieg jednorazowy).

## Quality (field_agree_gold, zadanie oferty, RS 1.6.1)

- R-base (strata4): field 98.48, oferty/h 735.75, decode 49.47.
- R-e7 (strata4, REPORT §8, klasa CLEAN): field 98.48 (+0.00), oferty/h 744.29 (+1.2%), decode 50.41 (+1.9%), expert hit 76.7, json 100.0.
- Q-e6 (strata3, klasa SUSPECT, REPORT §8): field 96.21 (-2.27 pp), oferty/h 698.49 (-5.1%), decode 44.34 (-10.4%); drugi przebieg Q-e6: field 96.21, oferty/h 677.26, decode 41.62.
- Brief podawał "RS e7 50.41 grammar": wartość 50.41 jest w REPORT §8 (R-e7), ale związek z grammar nie jest w źródle. UNVERIFIED.

## Wniosek

- e7 w 1.6.1: decode +1.0% do +10.4% zależnie od ctx i przebiegu; PPL +1.8% vs base. Zysk na granicy szumu przy ctx 512 i 16384.
- e6 w 1.6.1: PPL +5.5%; field w zadaniu ofert -2.27 pp w jednym przebiegu. Odradzane do czasu powtórki.
- e4, e5: PPL +28.9% i +13.7%. Brak pomiaru speed/field w 1.6.1.

## Brak pomiaru

- Speed i field dla e4, e5, e10, e12, e16 w 1.6.1: brak pomiaru.
- Komenda 1.6.1 dla e7 i e6: brak w REPORT.md.
