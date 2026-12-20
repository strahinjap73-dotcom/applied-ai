---
tip: pojam
aliases: [state]
izvor: "Sutton, R. S., Barto, A. G. (2018). Reinforcement Learning: An Introduction (2. izd.). MIT Press, odeljak 3.1 (The Agent-Environment Interface)"
---
# Stanje (state)

## Definicija
Stanje je vrsta [[Ulaz|ulaza]] u [[Odlučivanje|odlučivanju]] koje se ponavlja kroz vreme: opis sistema u jednom trenutku, sastavljen od podataka na osnovu kojih se u tom trenutku bira akcija.

## Primer
Stanje sistema za raspoređivanje transporta u fabrici [[Orion Precizni Delovi]] čine položaj AGV vozila, nivo baterije, otvoreni zahtevi za transport sa vremenom otvaranja, prohodnost prolaza (prolazi u kojima je skener vozila u poslednjih 15 minuta prijavio prepreku) i, za svaku od 12 mašina, preostalo vreme obrade sa materijalom koji ima uz sebe. Prva verzija stanja nije sadržala preostalo vreme obrade, nego samo otvorene zahteve. Politika tada nije mogla da razlikuje CNC-07, kojoj materijal ističe za 11 minuta, od CNC-03, kojoj ističe za 33 minuta, jer obe imaju otvoren zahtev, pa ih je tretirala isto.

## Napomene
- Stanje treba da sadrži sve što utiče na posledice akcije (Markovljevo svojstvo, vidi [[Markovljev proces odlučivanja]]). Ako ne sadrži, ista akcija u stanjima koja izgledaju isto daje različite ishode, što se ispoljava kao [[Neizvesnost|neizvesnost]].
- Stanje je ono što sistem beleži, a ne celokupno stanje sveta. Paleta ostavljena u prolazu utiče na trajanje vožnje, ali ulazi u stanje tek kada je neki sistem beleži: u Orionu je to skener vozila. Skener vidi samo prolaze kojima je vozilo nedavno prošlo, pa prohodnost ostalih ostaje nepoznata. Odlučivanje uz delimično vidljivo stanje je poglavlje.
- Izbor podataka koji ulaze u stanje je odluka projektanta, kao i izbor [[Nagrada|nagrade]].
