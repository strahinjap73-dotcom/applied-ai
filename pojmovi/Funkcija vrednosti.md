---
tip: pojam
aliases: [value function, funkcija vrednosti stanja, funkcija vrednosti akcije, action-value function, Q-funkcija]
izvor: "Sutton, R. S., Barto, A. G. (2018). Reinforcement Learning: An Introduction (2. izd.). MIT Press, odeljak 3.5 (Policies and Value Functions)"
---
# Funkcija vrednosti (value function)

## Definicija
Funkcija vrednosti je funkcija koja svakom [[Stanje|stanju]], ili svakom paru stanja i akcije, dodeljuje [[Predikcija|predikciju]] očekivanog [[Povrat|povrata]] koji će zadata [[Politika|politika]] ostvariti počev od tog stanja, odnosno od te akcije u tom stanju.

## Primer
U sistemu za raspoređivanje transporta u fabrici [[Orion Precizni Delovi]] funkcija vrednosti naučene politike procenjuje za stanje "sredina smene, vozilo kod skladišta, baterija 25%, dva otvorena zahteva" očekivani povrat do kraja smene od -11, odnosno 11 minuta zastoja. Za isto stanje sa baterijom 80% procena je -8, pa puna baterija u tom trenutku vredi oko 3 minuta zastoja. Funkcija vrednosti akcije za stanje sa 25% baterije daje -11 za punjenje odmah i -13 za dovoz šipki do CNC-07, pa politika bira punjenje.

## Napomene
- Funkcija vrednosti daje predikciju, a ne odluku. Politika iz nje bira akciju, na primer akciju sa najvećom vrednošću. U istom sistemu se tako kombinuju [[Analiza sadržaja|analiza sadržaja]] i [[Odlučivanje|odlučivanje]], kao kod prediktivnog održavanja.
- [[Nagrada]] je neposredna, a vrednost je dugoročna: akcija sa lošom nagradom (punjenje dok CNC-12 čeka) može imati najveću vrednost.
- Vrednost zavisi od politike. Isto stanje ima drugu vrednost uz pravilo "prvi prijavljen, prvi uslužen".
- Kao i svaka predikcija, procena može biti pogrešna, naročito u stanjima koja su se pri učenju retko javljala.
