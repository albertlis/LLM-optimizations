# chunk (--chunk N, rozmiar porcji prefill)

Status: 1.5.0: ODRZUCONE, 1.6.1: niezmierzone. Jedyne pomiary chunk 512 w `results/REPORT.md` są z RS 1.5.0 (poza zakresem); status ODRZUCONE z briefu nie ma pomiaru 1.6.1.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródła: `results/REPORT.md` §5 (wiersz `--chunk 512`, 1.5.0), §2 (1.5.0).

## Flagi

- `--chunk 512` (komenda 1.5.0 w REPORT "Komendy RS": S-chunk512, P-chunk512). Brak wiersza chunk w tabelach 1.6.1 (§8, §11).

## Wyniki RS 1.6.1

Brak pomiaru. Brak wierszy `--chunk` w REPORT §8, §10, §11.

## Uwaga o źródle

- Wyniki 1.5.0 (chunk 512 w REPORT §2 i §5) nie są liczone w tym pliku wg zakresu briefu (tylko RS 1.6.1).
- Brief twierdzi, że chunk 512 spada oferty/h i prefill; z 1.6.1 nie ma danych do potwierdzenia.
- Mechanizm spadku prefill (PCIe streaming per chunk): w REPORT §6 i prefill_diagnosis.md oznaczony HIPOTEZA.

## Co mierzyć dalej

- Chunk 512 vs domyślny (brak chunk), >= 5 przebiegów, ten sam prompt set. Metryka: prefill tok/s (med), decode med, oferty/h, field %, expert hit %.
