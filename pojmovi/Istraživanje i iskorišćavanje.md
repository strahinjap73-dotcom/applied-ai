---
tip: pojam
aliases: [exploration-exploitation trade-off, exploration and exploitation, dilema istraživanja i iskorišćavanja]
izvor: "Sutton, R. S., Barto, A. G. (2018). Reinforcement Learning: An Introduction (2. izd.). MIT Press, odeljci 1.1 i 2.2 (Action-value Methods)"
---
# Istraživanje i iskorišćavanje (exploration-exploitation trade-off)

## Definicija
Istraživanje i iskorišćavanje je [[Karakteristika|karakteristika]] [[Učenje potkrepljivanjem|učenja potkrepljivanjem]]: [[Politika|politika]] tokom učenja mora da bira između akcije za koju trenutno procenjuje da daje najveći [[Povrat|povrat]] (iskorišćavanje) i akcije čije posledice slabije poznaje (istraživanje). Samo iskorišćavanje ne otkriva bolje akcije, a samo istraživanje ne koristi ono što je naučeno.

## Primer
Pri učenju u simulatoru unutrašnjeg transporta fabrike [[Orion Precizni Delovi]] politika u 95% odluka bira akciju sa najvećom procenjenom vrednošću, a u 5% nasumičnu dozvoljenu akciju. Na početku je akcija sa najvećom procenjenom vrednošću gotovo uvek bila izvršavanje najstarijeg otvorenog zahteva, kao kod pravila "prvi prijavljen, prvi uslužen". Kroz nasumične akcije politika je isprobala dovoz šipki do CNC-07 pre nego što je mašina otvorila zahtev i otkrila da to smanjuje zastoj, jer CNC-07 i CNC-09 troše materijal najbrže. Bez istraživanja tu akciju ne bi ni isprobala.

## Napomene
- Iz ove karakteristike proizlazi [[Mogućnost|mogućnost]] da politika otkrije strategiju koju niko nije zadao, ali i [[Nedostatak|nedostatak]] da je deo akcija tokom učenja namerno lošiji od najboljih poznatih. Kada je loša akcija skupa ili opasna u stvarnoj okolini, nastaje problem [[Nebezbedno istraživanje|nebezbedno istraživanje]].
- Postupak iz primera, u kome se sa malom verovatnoćom ε bira nasumična akcija, zove se ε-pohlepni izbor (ε-greedy).
- Posle puštanja u rad istraživanje se obično smanjuje ili isključuje. Politika tada ne uči o promenama okoline, pa je izložena [[Promena raspodele podataka|promeni raspodele podataka]].
