# cache-aware-routing (bias routera w stronę ekspertów w VRAM)

Status: NIEZMIERZONE. Wg `results/cache_aware_routing.md`: brak bias cache-aware w kodzie RS v1.5.0 (bundle). Kod RS 1.6.1 sprawdzony (wg briefu): router bez bias, brak flagi/env RS. Zysk hit rate i wpływ na jakość: nieznane.

Baseline: [wyniki](../results/rtx4060-laptop-qwen4-35b.md). Źródło: `results/cache_aware_routing.md` (pytania 1–4 i wniosek).

## Mechanizm (z playbooka, nie zweryfikowany)

- Wzór: `z_i_new = z_i + lambda * I(i in VRAM)`, lambda w [0.15, 0.25]. Źródło: playbook sekcja 7.4 (cache_aware_routing.md, pyt. 1; playbook.md:238-245).
- Motywacja z playbooka: "+25-35% VRAM Hit Rate; eliminates 40 CPU<->GPU sync roundtrips per token". Brak dowodu w źródłach (cache_aware_routing.md pyt. 1 i wniosek: "playbook bez dowodu").
- Nazwa flagi/env: BRAK w playbooku.

## Stan RustingStrata (cache_aware_routing.md pyt. 2–4)

- RS 1.6.1 NIE ma bias cache-aware. `route_logits` (src/model.rs:1236-1247) robi softmax/sigmoid -> top_k -> renorm, bez dodatku do logitów. Router sprawdzony: DONE.
- `router_topk` (src/cuda/kernels.cu:6067) nie ma argumentu residency. Residency używane dopiero po wyborze expertów w moe_route (src/cuda/kernels.cu:6074-6086). Bias wymagałby zmiany sygnatury kernela i przekazania residency z ExpertCache (wniosek z powyższego, niezmierzone).
- Wg cache_aware_routing.md: bundle nie zawiera Cargo.toml ani wszystkich modułów -> nie da się skompilować z tych źródeł.
- Zmiana zmienia routing, więc zmienia wyjście modelu. Brak parytetu; wymaga pomiaru jakości.

## Co mierzyć (plan)

- Baseline: R-base (expert hit 75.1%, decode 49.47, field 98.48) w 1.6.1, >= 5 przebiegów (wg REPORT §10 rozrzut 34.55–49.47).
- Wariant bias: lambda 0.15 i 0.25. Metryka: expert hit %, decode med/p10, field %, json %, oferty/h.
- Kryterium: hit rate +X pp przy field spadek <= 1 pp. Wartość X ustalić przed pomiarem.
- Kontrola parytetu: `STRATA_FIXED_EXPERTS=1` (cache_aware_routing.md pyt. 2, USAGE:235) — do odtworzenia tego samego routingu przy porównaniu. Wymaga potwierdzenia że działa w 1.6.1.

## Brak pomiaru

- Wpływ na hit rate i decode: NIEZMIERZONE.
- Wpływ na jakość (field, json): NIEZBADANE (cache_aware_routing.md pyt. 4: "brak uruchomienia modelu, GPU zajete").
