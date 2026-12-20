---
tip: pojam
aliases: [reward, signal nagrade, funkcija nagrade, reward function]
izvor: "Sutton, R. S., Barto, A. G. (2018). Reinforcement Learning: An Introduction (2. izd.). MIT Press, odeljak 3.2 (Goals and Rewards)"
---
# Nagrada (reward)

## Definicija
Nagrada je vrsta [[Metrika uspeha|metrike uspeha]]: broj koji se dodeljuje posle svake akcije izabrane u nekom [[Stanje|stanju]] i kojim se izražava neposredna posledica te akcije po cilj [[Slučaj korišćenja|slučaja korišćenja]]. Pravilo po kome se nagrada određuje je funkcija nagrade. Nju zadaje projektant, a ne uči se.

## Primer
U sistemu za raspoređivanje transporta u fabrici [[Orion Precizni Delovi]] nagrada je minus broj minuta zastoja svih mašina zbog čekanja materijala od prethodne do ove odluke. Vozilo doveze šipke do CNC-07, a za to vreme CNC-12 stoji 3 minuta, pa je nagrada za tu akciju -3. Dobra posledica te akcije, to što CNC-07 neće stati, ne vidi se u ovoj nagradi, nego u kasnijim.

## Napomene
- Nagrada se odnosi na jedan korak, a [[Povrat|povrat]] na niz koraka. Politika ne bira akciju sa najvećom sledećom nagradom, nego onu sa najvećim očekivanim povratom.
- Funkcija nagrade je mesto na kome se cilj prevodi u broj. Ako se ne poklapa sa ciljem, politika ostvaruje veliku nagradu bez ostvarenja cilja: [[Hakovanje nagrade|hakovanje nagrade]].
- [[Ograničenje|Ograničenje]] se može uneti u nagradu kao kazna, ali to ga čini mekim: politika ga krši kad proceni da se isplati. Tvrdo ograničenje se sprovodi zabranom akcije. U Orionu, kada baterija padne ispod 20%, sistem dozvoljava samo punjenje, bez obzira na politiku.
