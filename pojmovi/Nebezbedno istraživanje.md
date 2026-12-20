---
tip: pojam
aliases: [unsafe exploration, safe exploration]
izvor: "Amodei, D., Olah, C., Steinhardt, J., Christiano, P., Schulman, J., Mané, D. (2016). Concrete Problems in AI Safety. arXiv:1606.06565, odeljak Safe Exploration; García, J., Fernández, F. (2015). A Comprehensive Survey on Safe Reinforcement Learning. Journal of Machine Learning Research, 16, 1437-1480"
---
# Nebezbedno istraživanje (unsafe exploration)

## Definicija
Nebezbedno istraživanje je [[Problem|problem]] [[Učenje potkrepljivanjem|učenja potkrepljivanjem]] u kome akcije izabrane radi [[Istraživanje i iskorišćavanje|istraživanja]] u stvarnoj [[Okolina|okolini]] izazivaju štetu ili narušavaju [[Ograničenje|ograničenja]] slučaja korišćenja pre nego što [[Politika|politika]] nauči da ih izbegava.

## Primer
Da je politika za raspoređivanje transporta u fabrici [[Orion Precizni Delovi]] učila direktno u hali, na početku bi birala akcije gotovo nasumično. Inženjer za AI sisteme je u simulatoru procenio da bi u prvih 20 smena učenja zastoj bio prosečno 95 minuta po smeni, umesto 46 uz dotadašnje pravilo. CNC-07, koja radi nalog N-2417, stajala bi toliko da bi nalog kasnio najmanje jedan dan, uz ugovornu kaznu od 200 EUR po danu. Rukovodilac skladišta zato nije dozvolio učenje u hali.

## Napomene
- Rešenja su [[Učenje u simulaciji|učenje u simulaciji]], učenje iz zapisa o radu ranije politike (poglavlje), zabrana opasnih akcija koju sprovodi sistem, a ne politika, i [[Ljudski nadzor|ljudski nadzor]].
- Bezbednost ljudi u hali ne zavisi od politike: AGV vozilo ima sigurnosni skener koji ga zaustavlja pred preprekom ili čovekom, bez obzira na izabranu akciju. Politika bira samo redosled zadataka, pa je šteta od istraživanja ovde zastoj, a ne nezgoda.
- Problem ne nestaje posle učenja ako politika nastavi da istražuje u radu. Zato se istraživanje u radu ograničava ili isključuje.
