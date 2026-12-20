---
tip: pojam
aliases: [policy, politika odlučivanja]
izvor: "Sutton, R. S., Barto, A. G. (2018). Reinforcement Learning: An Introduction (2. izd.). MIT Press, odeljak 3.5 (Policies and Value Functions)"
---
# Politika (policy)

## Definicija
Politika je [[AI tehnologija]] vrste [[Odlučivanje|odlučivanje]] zadata kao pravilo koje svakom [[Stanje|stanju]] dodeljuje akciju ili raspodelu verovatnoće nad raspoloživim akcijama.

## Primer
Sistem za raspoređivanje transporta u fabrici [[Orion Precizni Delovi]] koristi politiku koja iz stanja (položaj vozila, nivo baterije, otvoreni zahtevi za transport, prohodnost prolaza i preostalo vreme obrade uz svaku mašinu) bira sledeću akciju vozila. U stanju "vozilo kod skladišta, baterija 60%, otvoren zahtev za CNC-03 pre 12 minuta (materijala za još 33 minuta) i zahtev za CNC-07 pre 4 minuta (materijala za još 11 minuta)" naučena politika bira dovoz šipki do CNC-07. Pravilo "prvi prijavljen, prvi uslužen" je takođe politika, zadata ručno: u istom stanju bira CNC-03, jer je njen zahtev najduže otvoren, i CNC-07 staje.

## Napomene
- Politika je tehnologija, a [[Odluka|odluka]] je njen izlaz u jednom stanju: izbor jedne od raspoloživih akcija. Svaki korak politike je zato jedna odluka.
- Deterministička politika u istom stanju uvek bira istu akciju. Stohastička bira akciju sa nekom verovatnoćom, što se koristi i za [[Istraživanje i iskorišćavanje|istraživanje]].
- Politika ne mora biti naučena. Ručno zadato pravilo je takođe politika, u skladu sa odlukom da AI tehnologija obuhvata i pravila. Politika se dobija [[Učenje potkrepljivanjem|učenjem potkrepljivanjem]] kada se dobro pravilo ne zna unapred.
- Kvalitet politike se izražava očekivanim [[Povrat|povratom]], a procenjuje ga [[Funkcija vrednosti|funkcija vrednosti]].
