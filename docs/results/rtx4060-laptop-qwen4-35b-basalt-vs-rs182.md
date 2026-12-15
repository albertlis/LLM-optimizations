# Qwen4-35B-A3B na laptopie RTX 4060 8 GB: Basalt ada.6 vs RustingStrata 1.8.2

## TL;DR (aktualne, 2026-12-14)

- **Zalecenie (decyzja użytkownika):** Basalt ada.6 + pakiet Qwen4-35B-A3B NVFP4, `--kv nvfp4 --max-context 131072` (komenda w sekcji 1). Opcja `--vram-reserve-mib 256`: decode +6.6 % kod, +8.6 % JSON, +6.9 % oferty, −0.6 % proza. Ryzyko: ostrzeżenie `requests may stall` przy 169–236 MiB wolnego VRAM.
- **„default” w tym dokumencie = `--kv int8`** (nagłówek `server.log`, ANALYSIS_V4 sekcja 6), nie domyślne fp16 z dokumentacji producenta.
- **Decode (tok/s, pooled, concurrency 1, 4 starty, V4):** nvfp4 kod 104.93 / JSON 163.18 / oferty 164.37 / proza 94.71; default (int8) 103.90 / 160.15 / 163.37 / 94.10. Różnice nvfp4 vs default ≤ 1.9 % przy 4 startach, nierozstrzygnięte.
- **Prefill (tok/s, mediana, oferty):** nvfp4 2041.5 (TTFT med 1.160 s); default 2106.00 (1.125 s); res256 2186.00 (1.087 s). Prefill i decode raportowane osobno.
- **Pojemność kontekstu (V5 `capacity.csv`):** max modelu 131072. Przy reserve 256 ceiling 131072 dla wszystkich typów KV (fp16, int8, k8v5, k8v4, q4_0, nvfp4). Przy reserve 700 fp16 zatrzymuje się na 122112. KV przy pełnym kontekście: fp16 2.8 GiB, int8 1.5, k8v5 1.4, k8v4 1.2, q4_0 i nvfp4 1.0. Sloty expert cache zabrane przy pełnym kontekście: fp16 1579, int8 867, k8v5 774, k8v4 694, q4_0 i nvfp4 522 (`engine_block.log:29`).
- **Głębokość (V5 `depth.csv`, n=1 na głębokość):** nvfp4 prefill 1686 tok/s przy 9342 tok, 3322 tok/s przy 108051 tok. Decode klienta 80.21 → 72.72 tok/s (8k → 96k nominal).
- **Prefix cache (req 2 tej samej sesji, V5 depth):** cached 9577–108306 tok (nvfp4), TTFT 0.2 s przy każdej głębokości; int8 i q4_0 podobnie.
- **Granica kontekstu:** 120k nominal (prompt 131110 + max_tokens 256 > 131072) → HTTP 400 „requests are never truncated” (`C:\llm-bench\results\speed2\verify\v5\depth\kv-int8_r256\server.log:56`), nie OOM. Warunek: prompt + max_tokens ≤ 131072.
- **Jakość (tylko s1, 24 oferty, V4):** nvfp4 pola 95.1 %, default 95.8 %, res256 94.7 %; JSON valid 96/96 we wszystkich trzech. q4_0 niezmierzona.
- **Nie zmierzono w tym przebiegu:** RS 1.8.2, współbieżność, sesje dłuższe niż pojedyncze żądania.

## Aktualizacja 2026-12-14: finał V4 + kontekst V5

Zakres: finał V4 (Basalt ada.6, 3 konfiguracje × 4 starty), screening V12 (2 starty), pojemność i głębokość kontekstu V5. RS 1.8.2 w tym przebiegu NIE był mierzony. Starsze dane (2026-12-11) zostają niżej, bez zmian merytorycznych, oznaczone jako starsze.

Źródła: `C:\llm-bench\results\speed2\verify\v4\ANALYSIS_V4.md`, `...\verify\v12\ANALYSIS_B.md`, `...\verify\v5\capacity.csv`, `...\verify\v5\depth.csv`, plus logi w tych katalogach. Każda tabela ma źródło w nagłówku.

### 1. Zalecana komenda produkcyjna

```
basalt.exe serve C:\llm-bench\models\basalt\Qwen4-35B-A3B-NVFP4.basalt --gpu 0 --kv nvfp4 --max-context 131072 --reasoning-effort none
```

- Wymagany PATH z katalogiem `torch\lib` (bez tego brak `cublasLt64_13.dll`).
- Decyzja użytkownika: `--kv nvfp4` (zapas kontekstu dla opencode). Komenda nie zawiera `--python` i `--port`, które były w starszej konfiguracji (`--port 8091`).
- Opcjonalnie `--vram-reserve-mib 256` (potwierdzone w `meta.json`, `bas_res256`): decode +6.6 % (kod), +6.9 % (oferty), +8.6 % (JSON), proza −0.6 % (`ANALYSIS_V4.md` sekcja 8, d_pooled). Ostrzeżenie w `server.log`: `only N MiB of VRAM free, requests may stall`. Zmierzone N: 169 (`v5\capacity\kv-int8_r256_m131072\server.log:13`), 231–236 (`v4\bas_res256\r1..r4\server.log:11`), 215–233 (`v12\bas_res256\...\server.log:12`). Zakres z briefu „169–231” poszerzony do 169–236 po sprawdzeniu logów. Opcja niewymagana, ryzyko stall.

### 2. Metodyka V4 (`ANALYSIS_V4.md`, nagłówek i sekcja 8)

- Konfiguracje: `bas_default` (domyślna; V12 nagłówek: kv=int8, spec=8), `bas_res256` (`--vram-reserve-mib 256`), `bas_kv_nvfp4` (`--kv nvfp4`).
- 4 starty na konfigurację (r1–r4), przeplatane w czasie (znaczniki 20:15–21:06).
- Kolejność obciążeń rotowana: r1 proza→kod→oferty→JSON; r2 kod→oferty→JSON→proza; r3 oferty→JSON→proza→kod; r4 JSON→proza→kod→oferty (nazwy katalogów startów).
- `max_tokens` 1024 (`meta.json`, np. `v4\bas_res256\r1\...20261214-202004_s1\meta.json:25`).
- Prompty na start: proza 14, kod 6, oferty 24, JSON 24 (sekcja 8: n = 4 × to).
- Decode = pooled Σ(n−1) / Σ(e2e−TTFT) po wszystkich startach. Prefill, TTFT, e2e i oferty/h osobno.

### 3. Finał V4: tabele (`ANALYSIS_V4.md`, sekcja 8; jakość sekcje 4–5)

Decode, pooled, tok/s (Δ% vs default):

| Konfiguracja | Kod | JSON | Oferty | Proza |
|---|---:|---:|---:|---:|
| bas_default | 103.90 | 160.15 | 163.37 | 94.10 |
| bas_kv_nvfp4 | 104.93 (+1.0) | 163.18 (+1.9) | 164.37 (+0.6) | 94.71 (+0.6) |
| bas_res256 | 110.79 (+6.6) | 173.91 (+8.6) | 174.70 (+6.9) | 93.55 (−0.6) |

Oferty: prefill, TTFT, e2e, oferty/h (oferty/h tylko poglądowo):

| Konfiguracja | Prefill med (tok/s) | TTFT med (s) | e2e średni (s) | Oferty/h | Starty SLOW |
|---|---:|---:|---:|---:|---:|
| bas_default | 2106.00 | 1.125 | 1.935 | 1860 | 0 |
| bas_kv_nvfp4 | 2041.50 | 1.160 | 1.960 | 1837 | 0 |
| bas_res256 | 2186.00 | 1.087 | 1.828 | 1970 | 0 |

e2e średni, pozostałe obciążenia (s): kod default 5.684 / kv_nvfp4 5.902 / res256 5.444; JSON 2.124 / 2.129 / 1.999; proza 5.373 / 5.863 / 5.504.

SLOW (próg 0.90 × max startu): jedyny przypadek bas_res256 proza, start 20261214-202004, 78.10 tok/s (max 101.27).

Jakość (tylko s1, 1 start na konfigurację):
- JSON: json.loads OK 96/96 (100 %) dla wszystkich trzech konfiguracji (sekcja 4).
- Pola ofert vs gold (sekcja 5, 24/24 gold): default 95.8 %, kv_nvfp4 95.1 %, res256 94.7 %.
- Identyczne wyjścia vs default s1 (sekcja 3): kv_nvfp4 28.3 %, res256 29.8 %.

### 4. Screening V12 (`ANALYSIS_B.md`, sekcja 2; 2 starty, n=6 na start i obciążenie)

Mediana pooled client tok/s (Δ% vs bas_default):

| Konfiguracja | Kod | JSON | Oferty | Proza |
|---|---:|---:|---:|---:|
| bas_default | 111.79 | 168.64 | 168.38 | 89.88 |
| bas_spec0 (bez spekulacji) | 54.70 (−51.1) | 57.89 (−65.7) | 58.12 (−65.5) | 54.83 (−39.0) |
| bas_spec4 | 108.72 (−2.7) | 157.08 (−6.9) | 144.51 (−14.2) | 87.30 (−2.9) |
| bas_spec5 | 105.81 (−5.3) | 165.02 (−2.2) | 159.95 (−5.0) | 90.65 (+0.9) |
| bas_k8v4 | 108.76 (−2.7) | 153.99 (−8.7) | 153.26 (−9.0) | 88.94 (−1.0) |
| bas_ctx4096 | 108.97 (−2.5) | 169.28 (+0.4) | 160.12 (−4.9) | 88.71 (−1.3) |
| bas_pool4p | 99.11 (−11.3) | 155.81 (−7.6) | 151.25 (−10.2) | 79.38 (−11.7) |
| bas_resbud10 | 98.91 (−11.5) | 161.57 (−4.2) | 153.95 (−8.6) | 74.23 (−17.4) |
| bas_dflash2 | 102.21 (−8.6) | 167.14 (−0.9) | 157.50 (−6.5) | 86.98 (−3.2) |
| bas_anchor1 | 101.31 (−9.4) | 153.15 (−9.2) | 148.82 (−11.6) | 86.91 (−3.3) |
| bas_anchor2 | 104.58 (−6.4) | 169.56 (+0.5) | 169.65 (+0.8) | 90.42 (+0.6) |

Dryf anchorów: brief podawał do 14 %. W źródle największy spread start-median to 15.5 % (anchor1 proza, flaga BIMODAL). Różnice poniżej ~15 % w tym screeningu nie są rozstrzygnięte. Pełna tabela (także res256, kv_nvfp4) w `ANALYSIS_B.md` sekcja 2.

- Spekulacja działa: bez niej (spec0) decode −39 do −66 %.
- Determinizm: spec0 s2 vs s1 (ta sama konfiguracja) 29.2 % identycznych wyjść, n=24 (sekcja 3).
- JSON 100 % w każdym starcie (sekcja 4). Pola ofert 93.9–97.0 % (6/24 gold, sekcja 5).
- Brak wierszy CSV: bas_dmtp, bas_pleram, rs_mtp1, rs_draft (sekcja 7).

### 5. V5 pojemność (`capacity.csv`; KV z linii `kv … GiB … ceiling=` w `server.log`; sloty z `engine_block.log:29`)

| KV | ceiling r256 | ceiling r700 | KV GiB (log) | KiB/token | expert_slots (csv) r256 / r700 | sloty zabrane przy pełnym kontekście |
|---|---:|---:|---:|---:|---:|---:|
| fp16 | 131072 | 122112 (nie pełny) | 2.8 / 2.6 | 22.4 / 22.3 | 2171 / 1908 | 1579 |
| int8 | 131072 | 131072 | 1.5 | 12.0 | 2194 / 1931 | 867 |
| k8v5 | 131072 | 131072 | 1.4 | 11.2 | 2196 / 1933 | 774 |
| k8v4 | 131072 | 131072 | 1.2 | 9.6 | 2205 / 1942 | 694 |
| q4_0 | 131072 | 131072 | 1.0 | 8.0 | 2210 / 1946 | 522 |
| nvfp4 | 131072 | 131072 | 1.0 | 8.0 | 2210 / 1946 | 522 |

- KiB/token = X GiB × 1 048 576 / ceiling; ±0.4 KiB (log zaokrągla do 0.1 GiB).
- Model max = 131072 (`max_context` w `capacity.csv`). Wszystkie starty `start_ok=True`.
- Sloty zabrane: wg logu „the other X GiB of KV are the expert cache's last N slots until a request needs them”.

### 6. V5 głębokość (`depth.csv`; n=1 na głębokość i KV)

Request 1 (zimny prefill):

| KV | Depth (nominal) | pp (tok) | Prefill (tok/s) | TTFT srv (s) | Decode client (tok/s) | Hit % | dl |
|---|---:|---:|---:|---:|---:|---:|---:|
| int8 | 8000 | 9344 | 1792 | 5.3 | 75.63 | 69.2 | 2.2 |
| int8 | 16000 | 17656 | 3207 | 5.6 | 82.66 | 74.8 | 2.3 |
| int8 | 32000 | 34822 | 3404 | 10.3 | 83.59 | 73.6 | 2.3 |
| int8 | 64000 | 71825 | 3463 | 20.8 | 70.48 | 70.9 | 2.0 |
| int8 | 96000 | 108053 | 3324 | 32.6 | 66.13 | 65.5 | 1.9 |
| q4_0 | 8000 | 9343 | 1619 | 5.8 | 79.94 | 68.9 | 2.3 |
| q4_0 | 16000 | 17655 | 2686 | 6.6 | 82.6 | 75.1 | 2.2 |
| q4_0 | 32000 | 34822 | 2840 | 12.3 | 74.02 | 73.7 | 1.9 |
| q4_0 | 64000 | 71823 | 2886 | 25.0 | 78.09 | 72.3 | 2.2 |
| q4_0 | 96000 | 108053 | 2859 | 37.9 | 70.79 | 69.2 | 2.0 |
| nvfp4 | 8000 | 9342 | 1686 | 5.6 | 80.21 | 69.5 | 2.3 |
| nvfp4 | 16000 | 17658 | 3023 | 5.9 | 82.91 | 74.5 | 2.3 |
| nvfp4 | 32000 | 34821 | 3226 | 10.8 | 77.0 | 73.4 | 2.1 |
| nvfp4 | 64000 | 71825 | 3354 | 21.5 | 76.02 | 70.7 | 2.2 |
| nvfp4 | 96000 | 108051 | 3322 | 32.6 | 72.72 | 69.9 | 2.1 |

Request 2 (ten sam session, prefix cache): cached tokens, TTFT.

| Depth | int8 cached | q4_0 cached | nvfp4 cached | TTFT srv (s), wszystkie KV |
|---:|---:|---:|---:|---:|
| 8000 | 9576 | 9591 | 9577 | 0.2 |
| 16000 | 17911 | 17910 | 17913 | 0.2 |
| 32000 | 35077 | 35077 | 35076 | 0.2 |
| 64000 | 72080 | 72078 | 72080 | 0.2 |
| 96000 | 108308 | 108308 | 108306 | 0.2 |

- Prefix cache działa: req2 TTFT 0.2 s. `prefill_tps` w req2 (np. 47970) nie jest prefillem, bo prawie cały prompt jest z cache.
- Depth = nominal, pp = realne tokeny.
- 120000: HTTP 400 (`chat: <HTTPError 400: 'Bad Request'>`) dla int8, q4_0 i nvfp4. Przyczyna potwierdzona w `C:\llm-bench\results\speed2\verify\v5\depth\kv-int8_r256\server.log:56`: „prompt (131110 tokens) + max tokens (256) exceeds the context (131072); requests are never truncated”. Nie OOM. Brak pp w CSV, wartość 131110 z logu. Logi q4_0 i nvfp4 nie sprawdzone. Log podpowiada `--fit-max-tokens` (skraca max_tokens do wolnego miejsca).

### 7. Ograniczenia

- V4: 4 starty na konfigurację. Jakość tylko s1 (1 start), różnice 0.5–1.1 pkt nie rozstrzygnięte.
- V12: 2 starty, n=6 na start i obciążenie. Anchor1 proza BIMODAL (15.5 %).
- V5 głębokość: n=1 na głębokość i KV.
- Nondeterminizm przy temp 0: 29.2 % identycznych wyjść spec0 s1 vs s2 (V12 sekcja 3).
- Jakość KV: nvfp4 zmierzona tylko w V4 s1 (1 start, 24 oferty): pola 95.1 % vs 95.8 % default. q4_0 niezmierzona. Producent (`C:\llm-bench\src\basalt-ada\v0.7.2-ada.6\basalt-v0.7.2-ada.6-windows-x64\docs\models\qwen4-35b-a3b.md:66`, sprawdzone): „`--kv` `fp16` (default) or `int8` (recommended). `nvfp4`, `q4_0`, `k8v4` and `k8v5` are accepted as on Flash-Next and are not measured on this model.” Zalecenie producenta to int8; nvfp4 to decyzja użytkownika, poza zaleceniem producenta.
- Flagi z nagłówka `server.log` (ANALYSIS_V4 sekcja 6): `bas_default` = `kv=int8 ctx=8192 spec=8`; `bas_kv_nvfp4` i `bas_res256` = „NO HEADER”. Użycie `--kv nvfp4` w tych runach nie potwierdzone nagłówkiem (niezweryfikowane w tym przebiegu).
- RS 1.8.2 nie był w finale. Wcześniejsze wyniki RS `--mtp 1` (TL;DR starszej części): proza 40.7, oferty 51.0, JSON 37.2 tok/s. Inny przebieg, nie porównywalne 1:1.
- Różne wagi (NVFP4 vs GGUF UD-Q4_K_M) i concurrency 1: jak w starszej części.

### Artefakty (nowe)

- `C:\llm-bench\results\speed2\verify\v4\ANALYSIS_V4.md`
- `C:\llm-bench\results\speed2\verify\v12\ANALYSIS_B.md`
- `C:\llm-bench\results\speed2\verify\v5\capacity.csv`, `C:\llm-bench\results\speed2\verify\v5\depth.csv`
- Kopia: `%USERPROFILE%\PycharmProjects\LLM-optimizations\docs\results\rtx4060-laptop-qwen4-35b-basalt-vs-rs182.md`

---

## STARSZE: pomiar 2026-12-11 (nieaktualne względem finału V4 z 2026-12-14; zachowane bez zmian)

Pomiar z 2026-12-11 na laptopie, nie na maszynie referencyjnej. Porównanie dwóch silników z różnymi formatami wag. Każda liczba ma ścieżkę do artefaktu.

> [!WARNING]
> **Różne kwantyzacje.** RustingStrata (RS) używa GGUF `UD-Q4_K_M` (dwa shardy). Basalt używa własnej paczki `NVFP4` (`C:/llm-bench/models/basalt/Qwen4-35B-A3B-NVFP4.basalt`). Wynik to różnica silnik + format wag + jądra razem, nie sam silnik.

Sprzęt: RTX 4060 Laptop 8 GB (sm_89), 32 GB RAM, i5-13500H (bez AVX-512), Windows 11. Wolna RAM przy starcie serwera: 22.05 GB (RS) i 22.14 GB (Basalt), źródło: `meta.json` w katalogach `*_s1` (sekcja Artefakty).

Wersje:
- RustingStrata 1.8.2, `rustingstrata-windows-x86_64.exe`, sha256 `936f99ac0a8bb0dfaa409909789e60f84eec350db93e9d78d9e7430de6249588` (`meta.json`, pole `exe_sha256`).
- Basalt-Ada v0.7.2-ada.6, `basalt.exe`, sha256 pliku exe `a7709b0843500eff297c807218fa915cc08033ee95a43d02b5f185ef1f6e5189` (`meta.json`). Paczka zip: sha256 `f0082df7…` (wg briefu, nie sprawdzone w tym przebiegu).

### TL;DR (STARE, 2026-12-11, nieaktualne)

Basalt jest 2.3× do 4.3× szybszy w dekodowaniu i 2.3× do 3.3× szybszy end-to-end. Różnica rośnie wraz z ilością spekulacji, najbardziej przy gramatyce JSON (wiersz JSON: UNVERIFIED, patrz Caveaty → JSON).

Prefill = TTFT, decode = mediana `client_tps`, e2e = mediana (TTFT + n_tokens / client_tps) per żądanie. Wszystkie z CSV `C:\llm-bench\results\speed2\final\fin-*.csv`.

| Obciążenie | RS 1.8.2 `--mtp 1` decode | RS TTFT (prefill) | RS e2e | Basalt ada.6 decode | Basalt TTFT (prefill) | Basalt e2e | Basalt / RS decode | Basalt / RS e2e |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Proza (speed16, 256 tok) | 40.7 | 0.74 s | 7.01 s | 95.0 | 0.45 s | 3.08 s | 2.3× | 2.3× |
| Oferty bez formatu (prompt ~2.2k tok) | 51.0 | 2.67 s | 5.06 s | 163.6 | 1.16 s | 2.02 s | 3.2× | 2.5× |
| Oferty, JSON z gramatyką (1 start, UNVERIFIED) | 37.2 | 2.57 s | 6.97 s | 160.3 | 1.16 s | 2.13 s | 4.3× | 3.3× |

- Prefill ofert, RS: 2148 tok / 2.67 s ≈ 805 tok/s.
- Prefill ofert, Basalt: 2148 tok / 1.16 s ≈ 1850 tok/s (mediana TTFT). Zmierzone w logu `server.log:20` (`fin-bas6_offers_20261211-213306_s1`): `pp=2148/0c 1.7s 1285t/s tg=170 103.7t/s acc=85% dl=6.8`. Zakres 1285–1850 tok/s.
- e2e: wartości z briefu (6.98 / 3.07 / 5.04 / 2.01 / 6.94 / 2.12 s, metoda nieznana) różnią się o ≤0.6 % od przeliczenia z CSV. Stosunek e2e ofert to 2.5× (nie 2.6×: 5.04 / 2.01 = 2.51). Stosunek e2e JSON to 3.3× (nie 3.1×: 6.94 / 2.12 = 3.27). Tok/s e2e z briefu (33.6, 72.8, 23.9, 62.1, 22.5, 70.0) nie odtworzono, nie używane.

Ograniczenia, czytaj przed wdrożeniem:
- **Nie sprawdzono jakości wyjścia** (pola vs gold). Teksty nie były zapisywane. Mierzona jest tylko szybkość.
- Basalt: brak logu per żądanie, więc nie potwierdzono temperatury 0. Długości wyjść Basalt różnią się między startami, co może oznaczać niedeterminizm.
- Wkład FP8 (ada.6) i `--kv nvfp4` nie mierzone osobno. Współbieżność nie mierzona.
- JSON: prędkość nieporównywalna, dopóki wyjścia nie zostaną zwalidowane względem schematu (Caveaty → JSON).
- Próba efektywna: 8 promptów, te same 8 powtarzane w każdym starcie; JSON 1 start.

## Konfiguracja produkcyjna

Basalt (argv z `meta.json`, `fin-bas6_prose_20261211-213016_s1`):

```
basalt.exe serve C:/llm-bench/models/basalt/Qwen4-35B-A3B-NVFP4.basalt --python %USERPROFILE%/AppData/Local/Programs/Python/Python314/python.exe --port 8091 --gpu 0 --kv int8 --max-context 8192 --reasoning-effort none
```

- Wymagany `PATH` z katalogiem `torch\lib` (brakuje `cublasLt64_13.dll` bez tego). Źródło: `C:\llm-bench\results\speed2\REPORT.md:24`.
- Drafter: DFlash2 (drafter blokowy), okno spekulacji 8, 1 slot. Źródło: wg briefu. Plik `engine.log` nie znaleziony pod `C:\llm-bench\results` (Glob `**/engine.log` → No files found), więc nie potwierdzono.
- Cache ekspertów: 2067 slotów, 3.41 GiB VRAM. Ekspertów w RAM 15.0 GiB (12 GiB przypięte). Całkowite ładowanie 19.6 GiB (cuda0 5.6, ram 14.0). Wątki: 7 workerów puli + wątek hosta. Tabela n-gram PLE czytana z SSD bezpośrednio. CUDA graphs włączone. Jądra AVX-2 (wg briefu, z logów).
- ada.6 dodaje ścieżkę FP8 tensor-core dla macierzy hyper-connection na sm_89. Automatyczna, bez flagi. Źródło: `docs/precision/qwen4-35b-a3b.md:105,118` (Basalt, wg briefu). Wkład nie mierzony osobno.

RustingStrata 1.8.2 (argv z `meta.json`, `fin-rs-mtp1_prose_20261211-212845_s1`):

```
rustingstrata-windows-x86_64.exe serve --model %USERPROFILE%/PycharmProjects/Opel/tires_scraper/models/qwen4/UD-Q4_K_M/Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf --gpu --ctx 4096 --think false --no-webui --kv q4 --threads 8 --vram-margin 0 --fast-cpu --addr 127.0.0.1:8099 --mtp 1
```

- `--vram-margin 0` jest wymagane. Każda wartość >0 powoduje OOM (sekcja Problemy).
- Priorytet procesu: NORMAL (`meta.json`).
- Log serwera: `not calibrated on this machine, the defaults are used` (`server.log`, linia 4). Kalibracja nie została użyta.

Porównanie z dokumentem użytkownika: `%USERPROFILE%\PycharmProjects\LLM-optimizations\docs\results\rtx4060-laptop-qwen4-35b.md`. Tamten dokument jest na RS 1.6.1, nie 1.8.2, i pokazuje inne warianty flag.

## Metoda

Harness: `C:\llm-bench\harness\speed2.py`.

- Na każdy start: nowy serwer, priorytet Normal, 2 rozgrzewki odrzucone, 8 promptów, `max_tokens` 256, `temperature` 0 w żądaniu, jeden strumień (concurrency 1).
- Client tok/s = (n−1) / (t_last − t_first token). TTFT wykluczony z obliczeń tok/s (używany osobno w TL;DR).
- Server tok/s z linii `done` w logu serwera.
- Walidacja: różnica client vs server 0.25–1.79 % (112 wierszy CSV w 14 plikach, przeliczone z kolumn `client_tps` / `server_tps`). `REPORT.md:3` podaje 0.87–1.79 %, dolnej granicy nie odtworzono. Liczba wierszy to 112, nie 128. Zgodność `n_tokens` z `server.log` nie sprawdzona (wg briefu 128/128, nie zweryfikowano).
- Obciążenia:
  - proza: `data/mtbench/speed16.jsonl`,
  - oferty: `offers_v8.jsonl` (~2.2k tokenów promptu, bez `response_format`),
  - JSON: `offers.jsonl` z `response_format` (gramatyka).
- Finał: 3 starty w przeplocie RS/Basalt dla prozy i ofert. 1 start dla JSON.
- Przywracanie ustawień po pomiarze (wg briefu): `nvidia-smi -rgc`, `nvidia-smi -rmc`, `powercfg /setactive 381b4222-f694-41f0-9685-ff5bb260df2e`.

## Wyniki

### Finał: mediany per start (tok/s, client)

| Obciążenie | Konfiguracja | Start 1 / 2 / 3 | Mediana wszystkich żądań | Min–max żądania | Artefakt |
|---|---|---|---:|---:|---|
| Proza | RS 1.8.2 `--mtp 1` | 41.10 / 40.68 / 40.60 | 40.68 | 25.0–48.3 | `final\fin-rs-mtp1_prose_*.csv` |
| Proza | Basalt ada.6 | 94.72 / 94.99 / 94.30 | 94.99 | 73.5–109.7 | `final\fin-bas6_prose_*.csv` |
| Oferty | RS 1.8.2 `--mtp 1` | 50.84 / 51.50 / 50.73 | 51.02 | 40.2–55.5 | `final\fin-rs-mtp1_offers_*.csv` |
| Oferty | Basalt ada.6 | 169.87 / 161.68 / 159.67 | 163.62 | 102.4–180.7 | `final\fin-bas6_offers_*.csv` |
| JSON | RS 1.8.2 `--mtp 1` (1 start) | 37.24 | 37.24 | 31.5–38.0 | `final\fin-rs-mtp1_json_20261211-214606.csv` |
| JSON | Basalt ada.6 (1 start) | 160.30 | 160.30 | 102.1–176.8 | `final\fin-bas6_json_20261211-214747.csv` |

Rozrzut między startami: najwięcej Basalt oferty, 159.7–169.9 (6.4 %). RS proza: 40.6–41.1 (1.2 %). Próg `<7 %` z `REPORT.md:11` jest spełniony. Bimodalności, jak w dokumencie użytkownika (Gotcha 3), w tym przebiegu nie widać.

Stosunki decode: proza 95.0 / 40.7 = 2.3; oferty 163.6 / 51.0 = 3.2; JSON 160.3 / 37.2 = 4.3. Stosunki e2e: patrz TL;DR.

Obliczenia: skrypt `%USERPROFILE%\AppData\Local\Temp\claude\s\877852301135\scratchpad\speed2_stats.py` (tymczasowy katalog, może zniknąć; plik istnieje, 1.4K).

### Statystyki spekulacji z CSV

Kolumny `hit_rate` i `accept` z plików `final\*.csv` (mediany per start):

| Konfiguracja | Obciążenie | Hit rate ekspertów (%) | Akceptacja drafta (%) |
|---|---|---|---|
| Basalt ada.6 | Oferty | 81.8 / 81.8 / 82.1 | 82.0 / 82.0 / 80.5 |
| Basalt ada.6 | Proza | 66.2 / 66.2 / 66.2 | 73.5 / 74.0 / 74.0 |
| Basalt ada.6 | JSON | 81.2 | 81.5 |
| RS 1.8.2 `--mtp 1` | Oferty | 74.8 / 74.8 / 74.8 | brak kolumny (pusta) |
| RS 1.8.2 `--mtp 1` | Proza | 46.2 / 46.2 / 46.2 | brak kolumny (pusta) |
| RS 1.8.2 `--mtp 1` | JSON | 74.8 | brak kolumny (pusta) |

Liczby z briefu, których nie potwierdzono w CSV, są w sekcji Czego nie zweryfikowano.

### Screening (1 start, `runs\`)

Wg `REPORT.md:14-15` (nie przeliczone z CSV w tym przebiegu). Pliki katalogu `runs\` istnieją: `rs182-base`, `rs182-mtp1`, `rs182-mtp2`, `rs182-ngram`, `bas6-default`, `bas6-spec4`, `bas6-spec8`.

- RS 1.8.2, oferty / proza: bez spekulacji 33.2 / 26.4; `--mtp 1` 45.6 / 40.7; `--mtp 2` 43.4 / 38.5; `--spec-type ngram-mod` 34.7 / 36.0.
- Basalt ada.6, proza: default 94.3; `--spec 4` 90.0; `--spec 8` 93.4.

Wniosek: na RS `--mtp 1` jest najlepszy z testowanych; `--mtp 2` nie pomaga. Na Basalt spekulacja domyślna działa najlepiej na prozie.

## Dlaczego taka różnica

1. **Drafter blokowy (DFlash2).** Basalt szkicuje blok do 8 tokenów i weryfikuje go jednym przejściem w przód (okno 8: wg briefu). Oferty kopiują tekst z promptu, więc akceptacja jest wysoka: CSV `accept` mediana 81.5 % (24 żądania). Mechanizm kopiowania to hipoteza, wg briefu. Zmierzona mediana dl (tokeny na okno weryfikacji) dla ofert to 5.65, patrz sekcja Dlaczego dl≈5.6 na ofertach. RS `--mtp 1` daje max 2 tokeny na krok (wg briefu, nie zweryfikowano w tym przebiegu), więc sufit to ~2× względem bazy.
2. **Gramatyka wyłącza spekulację w RS.** Potwierdzone w dokumencie użytkownika, Gotcha 1 (`rtx4060-laptop-qwen4-35b.md:191`, `main.rs:3964`, RS 1.6.1, nie zweryfikowane dla 1.8.2). Basalt zachowuje spekulację pod gramatyką i przycina szkice (`docs/changelog/0.7.0.md:22`, `qwen38-flash-next.md:214-215`, wg briefu, nie zweryfikowano). Stąd największa różnica na JSON: RS spada z 51.0 (oferty) do 37.2 (JSON), czyli −27 %. Basalt spada z 163.6 do 160.3, czyli −2 %. Uwaga: czy gramatyka była aktywna także w Basalt, nie potwierdzono (Caveaty → JSON).
3. **Więcej ekspertów rezydentnych.** Basalt trzyma 2067 slotów w VRAM i 15.0 GiB w RAM (12 GiB przypięte). RS wg briefu ma 1650 z 10496 ekspertów na GPU. Hit rate z CSV: Basalt 81.8 %, RS 74.8 % (oferty).
4. **Kernele NVFP4 vs Q4_K_M.** Hipoteza. Nie mierzone.

Proza ma niższą akceptację (74.0 % Basalt, CSV), więc zysk jest mniejszy (2.3×).

## Dlaczego dl≈5.6 na ofertach

dl = tokeny na okno weryfikacji. Legenda w `server.log:1`: `acc=drafts accepted  dl=tokens per window`. Wartości dl są w liniach `done` logu serwera, nie w CSV. Mediany liczone z tych linii (bez 2 rozgrzewek na start):

| Obciążenie (Basalt ada.6) | Żądania | dl mediana | accept mediana (CSV) |
|---|---:|---:|---:|
| Oferty | 24 (3 starty × 8) | 5.65 | 81.5 % |
| Proza | 24 (3 starty × 8) | 3.6 | 74.0 % |
| JSON | 8 (1 start) | 5.7 | 81.5 % |

- Przykład, `server.log:20` (`fin-bas6_offers_20261211-213306_s1`): `pp=2148/0c 1.7s 1285t/s tg=170 103.7t/s acc=85% dl=6.8`.
- Krótkie prompty: `C:\llm-bench\results\basalt\server_bas_df.log:28`: `pp=40/0c 0.4s tg=256 69.9t/s acc=58% dl=2.0`.
- Ada.4 wczoraj (wg briefu, nie zweryfikowano w tym przebiegu): oferty pp≥2000, n=168, dl mediana 5.70, acc 84 %, decode 141 tok/s; proza pp<500 dl 4.0. Ada.6 oferty dl 5.65 (zmierzone), ada.6 proza dl 3.6 (zmierzone; brief podawał 3.45).
- Basalt bez spekulacji (`spec=0`): wg briefu 54 tok/s. Linie `done` w `C:\llm-bench\results\basalt\server_bas_s0.log:15–26` pokazują tg 47.0–54.1 t/s, bez pól acc/dl. Mediana nie policzona, UNVERIFIED.
- Arytmetyka, nie pomiar: 1000 / 54 = 18.5 ms na token bez spekulacji. Okno ~34 ms na 5.6 tokena (wg briefu, nie zweryfikowano) daje 5.6 / 0.034 = 165 tok/s, zgodnie z 163.6 zmierzonymi. Zgodność arytmetyczna, nie dowód.
- Kontrast RS: RS `--mtp 1` max 2 tokeny na krok (wg briefu). Wartość „~2” z wcześniejszej notatki dotyczy RS, nie Basalt. RS ngram(+mtp) ~2–3 tokeny (wg briefu, nie zweryfikowano).
- RS `--draft-model dflash2` na 1.6.1 nie dał zysku: `rtx4060-laptop-qwen4-35b.md:177` `51.21 (-1.0 % vs 51.72)`. Linia `:192` „registered candidate” nie dowodzi załadowania ani użycia modelu. Ładowanie niepotwierdzone.

## Współbieżność

Nie mierzono. Stan z dokumentacji (wg briefu):
- Basalt: `--max-running N`, domyślnie 1, do 64. Spekulacja zostaje per rozmowa przy wielu slotach (`docs/architecture/batching.md:16`). Przy zapełnianiu slotów dl spada w stronę 1.0 (`docs/running.md:96`).
- RS 1.8.2: `--parallel` do 4. MTP jest wyłączone przy `--parallel` (pomoc programu, `C:\llm-bench\results\speed2\help_rs182.txt`).

Wyniki z tej tabeli dotyczą wyłącznie concurrency 1.

## Problemy

1. **RS 1.8.2: `--vram-margin` >0 powoduje OOM na każdym żądaniu.** Komunikat: `out of memory: 1 MiB requested with 464 MiB of VRAM free would cut into the 512 MiB --vram-margin`. Obejście: `--vram-margin 0` (użyte w finale, `meta.json` argv).
2. **RS 1.8.2 `calibrate` jest nieużywalny.** Baseline failed, 12/21 prób failed. Wybiera konfigurację wg √(pp×tg), nie wg decode. Podczas kalibracji system padł: BugCheck 0x9F `DRIVER_POWER_STATE_FAILURE`, minidump `C:\WINDOWS\Minidump\121126-13140-01.dmp` (wg briefu, nie otwierany). Folder `C:\llm-bench\results\speed2\calib\` nie był analizowany.
3. **Dokument użytkownika nie odtworzony na 1.8.2.** `rtx4060-laptop-qwen4-35b.md` podaje RS 1.6.1: `--tail-skip 1` + ngram 75.8 tok/s; `--mtp 1` 83.02 tok/s (bez formatu, spekulacja wyłączona). Na 1.8.2 `--mtp 1` daje 51.0 w ofertach. Różnice wersji, sesji i obciążenia uniemożliwiają porównanie 1:1. Nie badane dalej, bo Basalt przewyższa wynik z dokumentu.
4. **Poprzedni przebieg Basalt ada.4.** `C:\llm-bench\results\basalt\summary.md` (wg briefu): pola oferty ~0.9 pkt poniżej RS po normalizacji null. Ta run nie mierzy jakości, więc nie wiadomo, czy ada.6 to zmienia.

## Caveaty

### JSON

- Linie gramatyki w logu Basalt `engine.log` (wg briefu: `1 windows checked, 0 masked resamples, 0 drafts pruned, 0 forced`, 242 linie, przy ~30 oknach na żądanie). W tym przebiegu nie znaleziono: Glob `**/engine.log` w `C:\llm-bench\results` → No files found; Grep `windows checked` w `C:\llm-bench\results\speed2\final` (glob `engine.log`) → 0 trafień; Grep `windows checked` w `fin-bas6_json_20261211-214747_s1` → 0 trafień.
- Skutek: gramatyka Basalt mogła być nieaktywna. Prędkość JSON nie jest porównywalna, dopóki wyjścia nie zostaną zwalidowane względem schematu. Wiersz JSON w TL;DR oznaczony UNVERIFIED.

### Uczciwość porównania

- Różne wagi: NVFP4 (Basalt) vs GGUF `UD-Q4_K_M` (RS), patrz ostrzeżenie na początku.
- KV: Basalt `--kv int8`, RS `--kv q4` (argv w sekcji Konfiguracja).
- Głębokość spekulacji: Basalt okno 8 (wg briefu) vs RS `--mtp 1`.
- Wyjścia różne: liczba tokenów na ten sam prompt różni się między silnikami. CSV ofert, idx 1: RS n_tokens 144, Basalt n_tokens 154.
- Temperatura 0 w Basalt nie potwierdzona. Nagłówek podaje temp=1.0 jako domyślny (wg briefu). Długości wyjść Basalt różnią się między startami, RS identyczne (wg briefu, nie zweryfikowano).
- Brak baseline Basalt `--spec 0` w tym przebiegu. Wcześniejszy plik `basalt\server_bas_s0.log` nie jest częścią tej tabeli.
- Zimny cache ekspertów: pierwsze mierzone żądanie po 2 rozgrzewkach (`server.log:20`, oferty start 1) ma hit 41.6 % i tg 103.7 tok/s. Kolejne żądania wyżej. Zakres ofert 102.4–180.7 tok/s (tabela Finał).

### Zakres

- „Ogólne użycie” pokryte tylko 8 promptami MT-Bench (proza) i ofertami. Brak kodu, długiego kontekstu i wielu tur.
- Nie testowane: `--kv k8v4`, `--kv k8v5`, `--kv nvfp4`, `--kv q4_0`.
- RS 1.8.2 z `--draft-model dflash2` nie testowany. Changelog 1.8.1 (wg briefu): poprawka wyboru GPU dla DFlash2, nie zweryfikowano.

## Czego nie zweryfikowano

- **Jakość wyjścia** (pola vs gold): nie sprawdzano, teksty nie zapisane.
- **Temperatura 0 w Basalt**: brak logu per żądanie. Długości wyjść różnią się między startami.
- **Degeneracyjne powtórzenia**: nie sprawdzano.
- **Wkład FP8 (`hc_fp8`)**: nie mierzony osobno.
- **`--kv nvfp4`**: nie testowane.
- **Współbieżność**: nie mierzona.
- **Rozbieżności liczb z briefu z CSV** (CSV ma pierwszeństwo):
  - akceptacja Basalt proza: brief 71 %, CSV 73.5–74.0 %;
  - hit rate Basalt proza: brief 69.4 %, CSV 66.2 %;
  - hit rate Basalt oferty: brief 81.9 %, CSV 81.8–82.1 % (zgodne w granicach zaokrągleń);
  - akceptacja Basalt oferty: brief 80.5 %, CSV mediana 82.0 % (starty 1–2) i 80.5 % (start 3);
  - hit rate RS oferty: brief 73.6 %, CSV 74.8 %.
- **Akceptacja MTP RS 96.7 %**: brak kolumny `accept` dla RS w CSV, nie zweryfikowano.
- **Gramatyka Basalt (`engine.log`)**: plik nie znaleziony, patrz Caveaty → JSON.
- **`n_tokens` 128/128 z `server.log`**: nie sprawdzono, patrz Metoda.

## Poprawki po weryfikacji (ten przebieg)

| Pozycja | Brief / poprzednia wersja | Zmierzone |
|---|---|---|
| dl mediana, proza Basalt | 3.45 | 3.6 (24 żądania, `server.log`) |
| e2e stosunek, oferty | 2.6× | 2.5× (5.06 / 2.02) |
| e2e stosunek, JSON | 3.1× | 3.3× (6.97 / 2.13) |
| client vs server tok/s | 0.87–1.79 % (`REPORT.md:3`) | 0.25–1.79 % (112 wierszy CSV) |
| liczba wierszy CSV | 128/128 | 112 wierszy w 14 plikach |
| linie gramatyki Basalt | 242 linie | nie znaleziono (`engine.log` brak) |
| dl ofert Basalt | ~5.6 (wg briefu) | 5.65 (24 żądania, zweryfikowane) |
| TTFT / decode / accept | wg briefu | zgodne z CSV (TTFT 0.74 / 0.45 / 2.67 / 1.16 s; accept Basalt oferty 81.5 %) |

## Artefakty

- Surowe dane finału: `C:\llm-bench\results\speed2\final\fin-*.csv` (14 plików).
- Per start: `C:\llm-bench\results\speed2\final\fin-*_s1\` (`server.log`, `nvsmi.csv`, `meta.json`).
- Screening: `C:\llm-bench\results\speed2\runs\` (`rs182-*`, `bas6-*`).
- Pomoc programów: `C:\llm-bench\results\speed2\help_rs182.txt`, `help_rs182_serve.txt`, `help_basalt_ada6.txt`, `help_basalt_ada6_serve.txt`.
- Kalibracja: `C:\llm-bench\results\speed2\calib\` (nie analizowano).
- Minidump: `C:\WINDOWS\Minidump\121126-13140-01.dmp`.
- Harness: `C:\llm-bench\harness\speed2.py`.
- Podsumowanie: `C:\llm-bench\results\speed2\REPORT.md` (kopia tego dokumentu).
- Wcześniejszy przebieg Basalt: `C:\llm-bench\results\basalt\summary.md`, `C:\llm-bench\results\basalt\server_bas_df.log`, `C:\llm-bench\results\basalt\server_bas_s0.log`.
- Dokument referencyjny: `%USERPROFILE%\PycharmProjects\LLM-optimizations\docs\results\rtx4060-laptop-qwen4-35b.md`.
