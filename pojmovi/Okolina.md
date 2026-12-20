---
tip: pojam
aliases: [environment, RL environment]
izvor: "Sutton, R. S., Barto, A. G. (2018). Reinforcement Learning: An Introduction (2. izd.). MIT Press, odeljak 3.1 (The Agent-Environment Interface)"
---
# Okolina (environment)

## Definicija
Okolina je izvor [[Ulaz|ulaza]] [[Politika|politike]]: sistem na koji deluju akcije koje politika bira i koji posle svake akcije prelazi u novo [[Stanje|stanje]] i vraća [[Nagrada|nagradu]]. Okolinu čini sve što politika ne kontroliše direktno.

## Primer
Okolina sistema za raspoređivanje transporta u fabrici [[Orion Precizni Delovi]] je hala: AGV vozilo sa baterijom, prolazi, punjač, skladište, 12 CNC mašina koje troše šipke različitom brzinom i sistem za praćenje proizvodnje koji otvara zahteve za transport. Politika bira samo koju akciju vozilo izvršava. Brzina vožnje, trajanje utovara, trenutak kada će mašina otvoriti novi zahtev i to da li je prolaz zakrčen paletama nisu pod njenom kontrolom. Posle akcije "dovezi šipke do CNC-07" okolina prelazi u stanje u kome je vozilo kod CNC-07 sa 54% baterije, a CNC-12 je u međuvremenu otvorila zahtev.

## Napomene
- Ne mešati sa [[Okruženje agenta|okruženjem agenta]] (agent harness), programom koji jezičkom modelu nudi alate i izvršava njihove pozive. Zato se za environment u učenju potkrepljivanjem piše okolina.
- Okolina nije kontekst iz `konteksti/`. Hala je deo konteksta Orion, a okolina je njen deo na koji deluju akcije jedne politike.
- Pri učenju okolina može biti stvarna hala ili simulator ([[Učenje u simulaciji|učenje u simulaciji]]). Razlika između njih je [[Jaz između simulacije i stvarnosti|jaz između simulacije i stvarnosti]].
- Matematički model okoline je [[Markovljev proces odlučivanja]].
