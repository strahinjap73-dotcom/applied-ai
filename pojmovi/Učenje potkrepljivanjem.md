---
tip: pojam
aliases: [reinforcement learning, RL, učenje podsticajem, učenje ojačavanjem]
izvor: "Sutton, R. S., Barto, A. G. (2018). Reinforcement Learning: An Introduction (2. izd.). MIT Press, odeljak 1.1 (Reinforcement Learning). http://incompleteideas.net/book/the-book-2nd.html"
---
# Učenje potkrepljivanjem (reinforcement learning)

## Definicija
Učenje potkrepljivanjem je pristup mašinskom učenju kojim se dobija [[AI tehnologija]] vrste [[Odlučivanje|odlučivanje]]. [[Politika]] se uči iz ponovljene interakcije sa [[Okolina|okolinom]]: u svakom koraku bira akciju, okolina prelazi u novo [[Stanje|stanje]] i vraća [[Nagrada|nagradu]], a politika se menja tako da bira akcije koje daju što veći očekivani [[Povrat|povrat]]. Ispravne akcije nisu unapred poznate ni označene, nego se do njih dolazi isprobavanjem.

## Primer
Sistem za raspoređivanje transporta u fabrici [[Orion Precizni Delovi]] posle svakog završenog zadatka bira sledeću akciju AGV vozila. Ranije je važilo pravilo "prvi prijavljen, prvi uslužen", uz koje su mašine stajale prosečno 46 minuta po smeni čekajući čelične šipke. Niko ne zna unapred koji je redosled najbolji, pa ne postoje primeri ispravnih odluka na kojima bi se model trenirao nadgledanim učenjem. Umesto toga, politika uči u simulatoru unutrašnjeg transporta: kroz hiljade simuliranih smena bira koji zahtev vozilo izvršava ili da li ide na punjenje, a posle svake akcije dobija nagradu jednaku negativnom broju minuta zastoja mašina od prethodne odluke. Posle učenja politika u simulatoru smanjuje zastoj na 18 minuta po smeni, jer je naučila da materijal doveze mašini pre nego što ga ponestane, a ne tek po redu otvaranja zahteva.

## Napomene
- Razlika od nadgledanog učenja: kod nadgledanog učenja za svaki ulaz postoji označen ispravan izlaz. Kod učenja potkrepljivanjem postoji samo nagrada, koja kaže koliko je akcija bila dobra, ali ne i koja bi bila najbolja, a posledica akcije se često vidi tek mnogo koraka kasnije.
- U literaturi se onaj ko uči i bira akcije zove agent. Baza piše politika, jer je [[AI agent]] u bazi uži pojam (akcije bira veliki jezički model). Politika naučena učenjem potkrepljivanjem nije AI agent.
- Isprobavanje u stvarnoj okolini može biti skupo ili opasno ([[Nebezbedno istraživanje|nebezbedno istraživanje]]), pa se politika najčešće uči u simulatoru ([[Učenje u simulaciji|učenje u simulaciji]]).
- Formalni model okoline je [[Markovljev proces odlučivanja]].
- Algoritmi učenja (Q-učenje, gradijent politike i drugi) su crna kutija. Baza opisuje ulaz, izlaz i karakteristike, a ne način na koji algoritam menja politiku.
