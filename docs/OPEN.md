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
- **cache-aware routing bias** — mierzyć: expert hit % i field % przy lambda 0.15 i 0.25 vs baseline (szczegóły: cache-aware-routing.md).
- **MTP single-stream recheck na Qwen4** — mierzyć: MTP ON vs OFF, single stream, >= 5 przebiegów, accept %, decode med (szczegóły: mtp.md).
- **--fast-cpu z --gpu A/B** — mierzyć: decode med i field % z `--fast-cpu` vs bez, w trybie `--gpu`. Źródło: REPORT §7 (komenda z --fast-cpu) i §8; w 1.6.1 nie ma wiersza bez --fast-cpu.
- **--parallel 1 vs 4 z STRATA_BATCH_MIN** — mierzyć: decode per request i agregat tok/s, prefill, shared memory (spill); szczegóły w parallel.md. Źródło USAGE.md:440 (brief) nie znalezione w bieżącym grep.
