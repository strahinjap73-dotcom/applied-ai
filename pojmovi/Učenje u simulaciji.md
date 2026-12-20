---
tip: pojam
aliases: [training in simulation, simulation-based training]
izvor: "Zhao, W., Queralta, J. P., Westerlund, T. (2020). Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey. IEEE Symposium Series on Computational Intelligence (SSCI 2020). arXiv:2009.13303"
---
# Učenje u simulaciji (training in simulation)

## Definicija
Učenje u simulaciji je [[Rešenje|rešenje]] za [[Nebezbedno istraživanje|nebezbedno istraživanje]] u kome [[Politika|politika]] uči [[Učenje potkrepljivanjem|učenjem potkrepljivanjem]] u programskom modelu stvarne [[Okolina|okoline]] (simulatoru), a u stvarnu okolinu se pušta tek naučena.

## Primer
Inženjer za AI sisteme u fabrici [[Orion Precizni Delovi]] napravio je simulator unutrašnjeg transporta iz tri meseca zapisa o transportu: raspored hale, brzina vozila, trajanje utovara i istovara, potrošnja baterije i učestalost zahteva svake mašine. Politika je u simulatoru odradila 20.000 simuliranih smena, što bi u hali, u dve smene pet dana nedeljno, trajalo oko 40 godina. Loše akcije tokom učenja nisu izazvale nijedan minut stvarnog zastoja.

## Napomene
- Rešenje uvodi nov problem: [[Jaz između simulacije i stvarnosti|jaz između simulacije i stvarnosti]].
- Simulator je dobar onoliko koliko i podaci od kojih je napravljen. Ono što zapisi ne beleže, na primer palete ostavljene u prolazu pri smeni smena, u simulatoru ne postoji.
- Simulator se koristi i za proveru politike pre puštanja u rad, ali rezultat važi za simulator, a ne za halu.
