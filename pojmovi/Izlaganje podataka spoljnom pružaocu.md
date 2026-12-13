---
tip: pojam
aliases: [izlaganje podataka pružaocu modela, data exposure to third-party provider]
izvor: "Nije pronađen izvor koji ovaj problem imenuje i definiše. Opisuju ga NTIA (2024). Dual-Use Foundation Models with Widely Available Model Weights, odeljak AI Model Weights (lokalno izvršavanje omogućava korišćenje modela bez deljenja podataka sa razvijačem). https://www.ntia.gov/programs-and-initiatives/artificial-intelligence/open-model-weights-report/background; Anthropic (2025). Confidential Inference via Trusted Virtual Machines. https://www.anthropic.com/research/confidential-inference-trusted-vms"
---
# Izlaganje podataka spoljnom pružaocu (data exposure to third-party provider)

## Definicija
Izlaganje podataka spoljnom pružaocu je [[Problem|problem]] u kome podaci koje AI tehnologija obrađuje dospevaju do spoljnog pružaoca modela ili usluge na koju se ona oslanja, pa vlasnik podataka ne može tehnički da kontroliše ko ih čita, koliko dugo se čuvaju i za šta se koriste. Ne proizlazi iz greške modela, nego iz toga što se model i usluge oko njega izvršavaju van organizacije.

## Primer
Pri uvođenju asistenta za kliničke smernice [[Poliklinika Lipa]] razmatrala je rešenje u kome sve usluge daje pružalac velikih jezičkih modela u oblaku. Podaci iz kartona tada bi napuštali polikliniku na tri mesta:
- pri izradi vektorske baze, jer se [[Isečak dokumenta|isečci]] kartona šalju pružaocu da izračuna njihove vektore;
- pri čuvanju, jer bi vektorska baza bila kod pružaoca, a iz vektora može da se rekonstruiše velik deo teksta (Morris i dr., 2023, EMNLP, doslovno rekonstruišu 92% tekstova od 32 tokena, a iz vektora kliničkih beleški i puna imena pacijenata);
- pri svakom pitanju, jer se pitanje lekara i pronađeni isečci kartona u [[Kontekst modela|kontekstu modela]] šalju modelu pružaoca.

Poliklinika sa pružaocem nema ugovor o obradi, pa bi svako od ta tri mesta prekršilo ograničenje da zdravstveni podaci ne napuštaju polikliniku. Zato je izabrala [[Model otvorenih težina|model otvorenih težina]], model za izračunavanje vektora i vektorsku bazu na svom serveru.

## Napomene
- Rešenja su izvršavanje modela i usluga u organizaciji, koje omogućava model otvorenih težina, [[Poverljivo računarstvo|poverljivo računarstvo]], kod koga podaci idu pružaocu, ali ih on ne može pročitati, i slanje samo podataka potrebnih za pitanje, bez podataka koji identifikuju osobu. Ugovor o obradi i ugovoreno nečuvanje podataka (zero data retention, ZDR) daju vlasniku pravnu kontrolu nad čuvanjem i upotrebom podataka, ali ne i tehničku: podaci su i dalje kod pružaoca, a vlasnik ne može da proveri šta se sa njima dešava. Poverljivo računarstvo vraća deo te tehničke kontrole.
- Problem postoji i kada pružalac poštuje ugovor i nema napadača, jer su podaci kod njega. Posledica zavisi od toga da li ih pružalac čuva, da li na njima trenira modele i ko kod njega može da ih pročita.
- Razlika od [[Neovlašćeno pronalaženje|neovlašćenog pronalaženja]]: tamo podaci stižu do korisnika unutar organizacije koji nema pravo da ih vidi, a ovde napuštaju organizaciju.
- Razlika od [[Prekomerno izlaganje resursa|prekomernog izlaganja resursa]]: tamo izvor daje agentu više podataka nego što zadatku treba, a ovde van organizacije odlaze i podaci koji su zadatku potrebni.
