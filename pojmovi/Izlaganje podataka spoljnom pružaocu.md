---
tip: pojam
aliases: [izlaganje podataka pružaocu modela, data exposure to third-party provider]
izvor: "Nije pronađen izvor koji ovaj problem imenuje i definiše. Opisuju ga NTIA (2024). Dual-Use Foundation Models with Widely Available Model Weights, odeljak AI Model Weights (lokalno izvršavanje omogućava korišćenje modela bez deljenja podataka sa razvijačem). https://www.ntia.gov/programs-and-initiatives/artificial-intelligence/open-model-weights-report/background; Anthropic (2025). Confidential Inference via Trusted Virtual Machines. https://www.anthropic.com/research/confidential-inference-trusted-vms"
---
# Izlaganje podataka spoljnom pružaocu (data exposure to third-party provider)

## Definicija
Izlaganje podataka spoljnom pružaocu je [[Problem|problem]] u kome podaci koje organizacija obrađuje [[AI tehnologija|AI tehnologijom]] dospevaju do spoljnog pružaoca modela ili usluge na koju se ta tehnologija oslanja, pa organizacija ne može tehnički da kontroliše ko ih čita, koliko dugo se čuvaju i za šta se koriste. Ne proizlazi iz greške modela, nego iz toga što se model i usluge oko njega izvršavaju van organizacije.

## Primer
Pri uvođenju asistenta za kliničke smernice [[Poliklinika Lipa]] razmatrala je rešenje u kome sve usluge daje pružalac velikih jezičkih modela u oblaku. Podaci iz kartona tada bi napuštali polikliniku na tri mesta:
- pri izradi vektorske baze, jer se [[Isečak dokumenta|isečci]] kartona šalju pružaocu da izračuna njihove vektore;
- pri čuvanju, jer bi vektorska baza bila kod pružaoca, a iz vektora može da se rekonstruiše velik deo teksta (Morris i dr., 2023, EMNLP, doslovno rekonstruišu 92% tekstova od 32 tokena, a iz vektora kliničkih beleški i puna imena pacijenata);
- pri svakom pitanju, jer se pitanje lekara i pronađeni isečci kartona u [[Kontekst modela|kontekstu modela]] šalju modelu pružaoca.

Poliklinika sa pružaocem nema ugovor o obradi, pa bi svako od ta tri mesta prekršilo ograničenje da zdravstveni podaci ne napuštaju polikliniku. Zato je izabrala [[Model otvorenih težina|model otvorenih težina]], model za izračunavanje vektora i vektorsku bazu na svom serveru.

## Napomene
- Organizacija je ona koja AI tehnologiju koristi i odgovara za podatke. Za podatke o ličnosti ona je rukovalac, a pružalac obrađivač, u smislu propisa o zaštiti podataka o ličnosti. U Lipi je rukovalac zdravstvenih podataka poliklinika, a ne pacijent. Problem postoji i za podatke koji nisu podaci o ličnosti, na primer za tehničku dokumentaciju fabrike.
- Tehnička kontrola znači da organizacija tehničkim sredstvima sama sprovodi i proverava šta se dešava sa podacima: gde se obrađuju, da li su šifrovani i koji ih program obrađuje. Pravna kontrola znači da je pružalac ugovorom obavezan da podatke obrađuje samo kako je dogovoreno, a da li to poštuje može da se proveri samo revizijom ili pred sudom. Ugovor o obradi i ugovoreno nečuvanje podataka (zero data retention, ZDR) daju pravnu kontrolu, ali ne i tehničku, jer su podaci i dalje kod pružaoca.
- Rešenja su izvršavanje modela i usluga u organizaciji, koje omogućava model otvorenih težina, [[Poverljivo računarstvo|poverljivo računarstvo]], kod koga podaci idu pružaocu, ali ih on ne može pročitati, pa organizacija dobija nazad deo tehničke kontrole, i slanje samo podataka potrebnih za pitanje, bez podataka koji identifikuju osobu.
- Problem postoji i kada pružalac poštuje ugovor i nema napadača, jer su podaci kod njega. Posledica zavisi od toga da li ih pružalac čuva, da li na njima trenira modele i ko kod njega može da ih pročita.
- Razlika od [[Neovlašćeno pronalaženje|neovlašćenog pronalaženja]]: tamo podaci stižu do korisnika unutar organizacije koji nema pravo da ih vidi, a ovde napuštaju organizaciju.
- Razlika od [[Prekomerno izlaganje resursa|prekomernog izlaganja resursa]]: tamo izvor daje agentu više podataka nego što zadatku treba, a ovde van organizacije odlaze i podaci koji su zadatku potrebni.
