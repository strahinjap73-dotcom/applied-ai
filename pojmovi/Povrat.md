---
tip: pojam
aliases: [return, kumulativna nagrada, cumulative reward, diskontovani povrat, discounted return]
izvor: "Sutton, R. S., Barto, A. G. (2018). Reinforcement Learning: An Introduction (2. izd.). MIT Press, odeljak 3.3 (Returns and Episodes)"
---
# Povrat (return)

## Definicija
Povrat je vrsta [[Metrika uspeha|metrike uspeha]] za niz akcija: zbir [[Nagrada|nagrada]] od nekog koraka do kraja epizode, u kome se nagrada dobijena k koraka kasnije množi faktorom umanjenja γ na k-ti stepen, gde je 0 ≤ γ ≤ 1. Epizoda je niz koraka od početnog do završnog [[Stanje|stanja]], posle koga interakcija počinje iz početka.

## Primer
U sistemu za raspoređivanje transporta u fabrici [[Orion Precizni Delovi]] epizoda je jedna smena od 8 sati, sa oko 60 odluka. Uz γ = 1 povrat smene je minus ukupan zastoj mašina u toj smeni: prosečno -46 uz pravilo "prvi prijavljen, prvi uslužen" i -18 uz naučenu politiku u simulatoru. Uz γ = 0,95 zastoj kasnije u smeni ima manju težinu: 10 minuta zastoja 20 odluka posle tekuće ulazi u povrat kao 10 × 0,95^20 ≈ 3,6 minuta.

## Napomene
- Povrat za niz odluka ima ulogu koju [[Funkcija cilja|funkcija cilja]] ima za jednu odluku. Pošto je ishod svake akcije neizvestan, [[Politika|politika]] se bira tako da maksimizuje očekivani povrat.
- Faktor umanjenja bira projektant. Kada je blizu 1, politika vodi računa o dalekim posledicama, ali sporije uči. Kada je mali, politika je kratkovida: na primer, vozilo ne ide na punjenje dok ga sistem na to ne primora, iako bi punjenje u mirnijem delu smene smanjilo kasniji zastoj.
- Kod zadataka bez kraja, na primer kada se rad ne deli na smene, potreban je γ < 1 da bi povrat bio konačan.
