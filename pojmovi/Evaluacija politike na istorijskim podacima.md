---
tip: pojam
aliases: [off-policy evaluation, OPE, evaluacija politike van mreže]
izvor: "Sutton, R. S., Barto, A. G. (2018). Reinforcement Learning: An Introduction (2. izd.). MIT Press, odeljak 5.5 (Off-policy Prediction via Importance Sampling); Levine, S., Kumar, A., Tucker, G., Fu, J. (2020). Offline Reinforcement Learning: Tutorial, Review, and Perspectives on Open Problems. arXiv:2005.01643"
---
# Evaluacija politike na istorijskim podacima (off-policy evaluation)

## Definicija
Evaluacija politike na istorijskim podacima je [[Evaluacija|evaluacija]] u kojoj se očekivani [[Povrat|povrat]] nove [[Politika|politike]] procenjuje iz zapisa o radu druge politike u stvarnoj [[Okolina|okolini]] (stanja, izabrane akcije i dobijene nagrade), bez puštanja nove politike u rad.

## Primer
Posle jaza između simulacije i stvarnosti inženjer za AI sisteme u fabrici [[Orion Precizni Delovi]] želi da proceni dopunjenu politiku pre nego što je ponovo pusti u halu. Zapisi o transportu nastali uz pravilo "prvi prijavljen, prvi uslužen" ne sadrže nijedan slučaj u kome je vozilo dovezlo materijal pre zahteva, jer to pravilo tu akciju nikada ne bira. Baš akcije po kojima se nova politika razlikuje ne mogu se proceniti iz tih zapisa. Rukovodilac skladišta je zato odobrio dve nedelje rada u kojima je sistem u 10% odluka birao nasumičnu dozvoljenu akciju i beležio verovatnoću izbora. Zastoj je te dve nedelje bio 49 umesto 46 minuta po smeni. Iz novih zapisa procena za dopunjenu politiku bila je od 20 do 27 minuta po smeni, a u hali je izmereno 22.

## Napomene
- Razlika od [[Retrospektivno testiranje|retrospektivnog testiranja]]: tamo se predikcija poredi sa ishodom koji se dogodio bez obzira na nju. Ovde akcije menjaju okolinu, pa ishod akcija koje nisu izabrane nije poznat i mora se proceniti.
- Procena je moguća samo za akcije koje je ranija politika bar ponekad birala. Deterministička ranija politika ne daje takve podatke.
- Očekivani povrat je prosek i ne pokazuje rizik retkih, izrazito loših ishoda. Dve politike sa prosekom od 22 minuta mogu se razlikovati u tome koliko često smena pređe 60 minuta zastoja. Zato se uz prosek procenjuju i mere najveći zastoj u smeni i udeo smena iznad prihvatljive granice.
- Procena je neizvesna, pa se navodi interval, a ne jedan broj. Ona ne zamenjuje merenje u radu, ali smanjuje rizik da se u halu pusti lošija politika.
