---
tip: pojam
aliases: [unauthorized retrieval]
izvor: "OWASP Top 10 for LLM Applications 2025, LLM08 Vector and Embedding Weaknesses, tačka Unauthorized Access & Data Leakage i mera Permission and access control. https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/; Microsoft Learn. Document-Level Access Control (Azure AI Search). https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview"
---
# Neovlašćeno pronalaženje (unauthorized retrieval)

## Definicija
Neovlašćeno pronalaženje je [[Problem|problem]] u kome pretraga u okviru [[AI tehnologija|AI tehnologije]] vrati korisniku [[Isečak dokumenta|isečak]] ili zapis koji on u izvornom sistemu nema pravo da vidi, jer se ovlašćenja izvornog sistema ne primenjuju na pretragu. Pronađeni sadržaj ulazi u [[Kontekst modela|kontekst modela]] i odatle može da dospe u odgovor.

## Primer
U prvoj verziji sistema za nacrte radnih instrukcija u fabrici [[Orion Precizni Delovi]] u vektorsku bazu stavljeni su, uz tehničku dokumentaciju, i izveštaji o troškovima proizvodnje po nalogu iz ERP sistema, da bi nacrt mogao da navede trošak obrade. Izveštaji sadrže i troškove rada po operateru, sa imenima i zaradama. Tehnolog u ERP sistemu nema pristup kadrovskoj evidenciji, ali na pitanje o trošku obrade kućišta za nalog N-2417 pretraga vrati isečak sa zaradama operatera na CNC-07, a model ga navede u odgovoru. Izveštaji su posle toga uklonjeni iz baze.

## Napomene
- Razlika od [[Prekomerno izlaganje resursa|prekomernog izlaganja resursa]]: tamo agent ima pravo pristupa, ali dobija više nego što mu zadatak traži, pa je prekršena minimizacija podataka. Ovde korisnik dobija ono na šta nema pravo, pa je prekršena kontrola pristupa. Test je da li bi korisnik u izvornom sistemu smeo da otvori taj zapis. U Orionu iste zarade u prvom slučaju dobija agent koji sme da čita ERP, a u drugom tehnolog koji ne sme.
- Problem nastaje i bez indeksa: kada agent pretražuje izvor preko servisnog naloga koji vidi sve zapise, umesto sa ovlašćenjima korisnika.
- Rešenje je da pretraga primenjuje ovlašćenja izvora: uz svaki isečak se čuva ko sme da ga vidi, a pretraga vraća samo dozvoljene. Ako se ovlašćenja u indeks prenose sa zakašnjenjem, oduzeto pravo važi tek posle prenosa.
- Ne podrazumeva napadača. Nije ni [[Curenje podataka|curenje podataka]], koje u bazi ima značenje iz mašinskog učenja.
- Razlika od [[Izlaganje podataka spoljnom pružaocu|izlaganja podataka spoljnom pružaocu]]: tamo podaci napuštaju organizaciju, a ovde stižu do pogrešnog korisnika unutar nje. Zato ga lokalno izvršavanje modela ne rešava.
