---
tip: pojam
aliases: [Markov decision process, MDP]
izvor: "Puterman, M. L. (1994). Markov Decision Processes: Discrete Stochastic Dynamic Programming. Wiley; Sutton, R. S., Barto, A. G. (2018). Reinforcement Learning: An Introduction (2. izd.). MIT Press, odeljak 3.1"
---
# Markovljev proces odlučivanja (Markov decision process)

## Definicija
Markovljev proces odlučivanja je matematički model [[Okolina|okoline]] u [[Odlučivanje|odlučivanju]] kroz niz koraka. Zadat je skupom [[Stanje|stanja]], skupom akcija, verovatnoćama prelaza iz stanja u stanje za svaku akciju i funkcijom [[Nagrada|nagrade]], pri čemu naredno stanje i nagrada zavise samo od trenutnog stanja i izabrane akcije, a ne i od ranijih (Markovljevo svojstvo).

## Primer
Raspoređivanje transporta u fabrici [[Orion Precizni Delovi]] opisuje se kao Markovljev proces odlučivanja. Stanja su kombinacije položaja vozila, nivoa baterije, otvorenih zahteva, prohodnosti prolaza i preostalog vremena obrade uz svaku mašinu. Akcije su: izvršiti jedan od otvorenih zahteva, dovesti materijal mašini koja još nije otvorila zahtev, otići na punjenje ili čekati. Verovatnoće prelaza opisuju, na primer, koliko često mašina otvori novi zahtev za vreme jedne vožnje. Nagrada je minus broj minuta zastoja. Ako se iz stanja izostavi preostalo vreme obrade, Markovljevo svojstvo ne važi: da li će CNC-07 uskoro stati zavisi od toga kada je poslednji put dobila materijal, a stanje to ne pokazuje.

## Napomene
- Verovatnoće prelaza u praksi nisu poznate. [[Učenje potkrepljivanjem]] uči politiku isprobavanjem, bez da ih eksplicitno zna. Simulator ih zadaje približno.
- Markovljev proces odlučivanja je model okoline, a ne AI tehnologija. Rešenje modela je [[Politika|politika]] sa najvećim očekivanim [[Povrat|povratom]].
- Kada je stanje samo delimično vidljivo, model je delimično opažljiv Markovljev proces odlučivanja (poglavlje). Kada postoji samo jedno stanje, model se svodi na problem višerukog bandita (poglavlje).
