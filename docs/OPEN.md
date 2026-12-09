# OPEN — metody NIEZMIERZONE

Jedna linia na metodę. Co mierzyć = minimalny pomiar przed decyzją. Wszystkie pomiary w RS 1.6.1, >= 5 przebiegów, jedno okno czasowe, metryki: decode med/p10, prefill, field_agree_gold %, json %, oferty/h (wynik illustracyjny), VRAM peak, expert hit %. Baseline: [wyniki](results/rtx4060-laptop-qwen4-35b.md).

- **Pin-by-need** — mierzyć: decode med/p10 i expert hit % vs baseline R-base (49.47 tok/s, hit 75.1%).
- **HugePages** — mierzyć: decode med/p10 i prefill tok/s z włączonymi vs wyłączonymi huge pages; ten sam model i prompt set.
- **ASPM** — mierzyć: decode med/p10 i stabilność (rozrzut przebiegów) przy ASPM on vs off.
- **GBNF variants / llguidance** — mierzyć: json % i field % oraz decode med przy każdym wariancie gramatyki; czas generacji.
- **prompt fusion** — mierzyć: prefill tok/s i field % przy połączonych vs osobnych promptach.
- **router anchor suffix** — mierzyć: expert hit % i field % z sufiksem kotwicy vs bez.
- **rustingstrata calibrate** — mierzyć: wartość chunk/parametrów z calibrate vs domyślne; prefill tok/s i decode med.
- **expert-profile** — mierzyć: expert hit % i decode med przy profilu eksperckim vs bez.
- **slot save / cache-reuse** — mierzyć: prefill tok/s przy ponownym użyciu slotu (cache reuse) vs cold; liczba tokenów z cache.
- **lookup-cache-dynamic** — mierzyć: decode med i accept % (jeśli spec aktywny; patrz ngram-spec.md, accept nieobserwowalny w S-series).
- **cross-layer lookahead** — mierzyć: expert hit % i decode med vs baseline.
- **split-MoE overlap** — mierzyć: decode med i czas per token (overlap CPU/GPU); VRAM peak.
- **Markov MEP** — mierzyć: expert hit % (przewidywanie następnego eksperta) i decode med.
- **ping-pong arena** — mierzyć: decode med i rozrzut; w REPORT §8 jest wiersz Q-arena-pin (nazwa różna, związek NIEPOTWIERDZONY). Porównać z Q-base w tym samym oknie.
- **asym expert quant** — mierzyć: field % i json % oraz decode med przy różnej kwantyzacji eksperta; VRAM peak.
- **REAP pruning** — mierzyć: field % i PPL vs base (metoda PPL jak w expert-count.md) oraz decode med.
- **GGUF reorder** — mierzyć: decode med i prefill tok/s na tym samym modelu po przeorganizowaniu; czas ładowania.
- **cache-aware routing bias** — mierzyć: expert hit % i field % przy lambda 0.15 i 0.25 vs baseline (szczegóły: cache-aware-routing.md). Częściowo (P6-2, λ 0.2, 1 przebieg, RS 1.6.1): hit 72.6 → 88.7 %, field 98.11 → 96.97 %, decode +3.5 % (w szumie). Do zrobienia: ≥5 przebiegów, λ 0.15 i 0.25, KLD/PPL.
- **MTP single-stream recheck na Qwen4** — mierzyć: MTP ON vs OFF, single stream, >= 5 przebiegów, accept %, decode med (szczegóły: mtp.md). Częściowo (P6-3a vs P6-3cn, prompt stary, bez formatu, 1 przebieg): 83.02 vs 60.65 tok/s, accept 98.79 %. Brak ≥5 przebiegów i brak spec-off na prompcie v8.
- **--fast-cpu z --gpu A/B** — mierzyć: decode med i field % z `--fast-cpu` vs bez, w trybie `--gpu`. Źródło: REPORT §7 (komenda z --fast-cpu) i §8; w 1.6.1 nie ma wiersza bez --fast-cpu. Częściowo (P6-8 bez flagi vs P6-0 z flagą, `--gpu`, 1 przebieg): 56.55 vs 53.98 tok/s, w szumie. Pozostaje: „Without --gpu” (USAGE.md:157).
- **--parallel 1 vs 4 z STRATA_BATCH_MIN** — mierzyć: decode per request i agregat tok/s, prefill, shared memory (spill); szczegóły w parallel.md. Źródło USAGE.md:440 (brief) nie znalezione w bieżącym grep. Częściowo (P6-5 vs P6-4): 13.14 vs 13.44 tok/s na slot, bez efektu (1 przebieg).
- **MTP / dflash / ngram przy --parallel >1** — blokada w kodzie (src/gpu_model.rs:1589 `mtp.is_none()`; src/main.rs:858, 883). Patch per slot: szacunek autora (VERIFY.md:37), niezmierzony.
- **Spekulacja na v8, par1** — nospec vs ngram-mod vs mtp1 na prompcie v8 bez formatu; dziś tylko mtp1 (P7-1, P7-2). ≥5 przebiegów.
- **par8 / par16 bez spill** — wyniki P8 mają spill 474–1147 MiB (bramka wyłączona). Czysty pomiar wymaga zmiany ctx/KV/marginesu.
- **Przyczyna ~2.5 s/zapytanie przy --parallel 4** — niewyjaśniona (VERIFY.md:40).
- **vram-margin 1024** — efekt niejednoznaczny: P6-9 vs P6-0 +10.2 % decode; P7-2 vs P7-1 −1.6 % decode, −3.6 % s/req. Hit spada 72.6 → 66.7 %. ≥5 przebiegów.
