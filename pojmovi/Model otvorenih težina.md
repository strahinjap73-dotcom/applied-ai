---
tip: pojam
aliases: [open-weight model, model sa otvorenim težinama]
izvor: "NTIA (2024). Dual-Use Foundation Models with Widely Available Model Weights. National Telecommunications and Information Administration, odeljak AI Model Weights. https://www.ntia.gov/programs-and-initiatives/artificial-intelligence/open-model-weights-report/background"
---
# Model otvorenih težina (open-weight model)

## Definicija
Model otvorenih težina je [[Veliki jezički model|veliki jezički model]] čije težine, odnosno naučene parametre, razvijač objavljuje za preuzimanje, pa korisnik može da izvršava model na sopstvenom hardveru, bez slanja ulaza razvijaču.

## Primer
[[Poliklinika Lipa]] nema ugovor o obradi sa pružaocem velikih jezičkih modela u oblaku, pa asistent za kliničke smernice koristi model otvorenih težina na serveru poliklinike. Pitanja lekara, isečci kartona i odgovori ne napuštaju polikliniku. Cena je manji model i slabiji odgovori na složena pitanja, a poliklinika sama održava server i ažurira model.

## Napomene
- Otvorene težine omogućavaju lokalno izvršavanje, ali ga ne podrazumevaju. Model otvorenih težina može da se izvršava i u oblaku, a zatvoreni model kod korisnika, ako to pružalac ponudi. Ograničenju da podaci ne napuštaju polikliniku odgovara mesto izvršavanja, a ne samo objavljene težine.
- Model otvorenih težina nije nužno model otvorenog koda. Podaci za treniranje i kod obično nisu objavljeni, a licenca može da ograniči upotrebu.
- NTIA (2024) navodi i drugu stranu: razvijač ne vidi kako se model otvorenih težina koristi, a ugrađenih zaštita ima manje nego kod zatvorenih modela.
- Pojam važi za svaki model, a baza ga koristi za velike jezičke modele.
- Lokalno izvršavanje koje omogućava je rešenje za [[Izlaganje podataka spoljnom pružaocu|izlaganje podataka spoljnom pružaocu]]. Drugo rešenje za isti problem je [[Poverljivo računarstvo|poverljivo računarstvo]].
- Lokalno izvršavanje ne rešava [[Neovlašćeno pronalaženje|neovlašćeno pronalaženje]], jer se ono dešava unutar organizacije.
