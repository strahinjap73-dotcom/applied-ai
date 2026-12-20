---
tip: pojam
aliases: [sim-to-real gap, reality gap]
izvor: "Zhao, W., Queralta, J. P., Westerlund, T. (2020). Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey. IEEE SSCI 2020. arXiv:2009.13303; Tobin, J. i dr. (2017). Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World. IROS 2017. arXiv:1703.06907"
---
# Jaz između simulacije i stvarnosti (sim-to-real gap)

## Definicija
Jaz između simulacije i stvarnosti je [[Problem|problem]] nastao iz [[Učenje u simulaciji|učenja u simulaciji]] u kome se simulator i stvarna [[Okolina|okolina]] razlikuju u stanjima, posledicama akcija ili njihovim verovatnoćama tako da [[Politika|politika]] naučena u simulatoru u stvarnoj okolini ostvaruje lošiju [[Metrika uspeha|metriku uspeha]] nego u simulatoru.

## Primer
U simulatoru unutrašnjeg transporta fabrike [[Orion Precizni Delovi]] naučena politika je smanjila zastoj na 18 minuta po smeni, a u prvoj nedelji u hali zastoj je bio 31 minut. Simulator nije sadržao to što se pri smeni smena palete sa gotovim delovima ostavljaju u prolazu kod CNC-09 i CNC-10, pa vožnja do CNC-11 i CNC-12 tada traje dvostruko duže. Politika je u tom periodu slala vozilo na drugi kraj hale računajući sa trajanjem vožnje koje u hali ne važi. Kada je inženjer za AI sisteme dodao zakrčenje prolaza u simulator, a prohodnost prolaza u stanje, i politika ponovo učila, zastoj u hali je pao na 22 minuta.

## Napomene
- Razlika koja ne menja metriku uspeha nije jaz. Simulator nikada nije isti kao stvarnost, a problem nastaje tek kada razlika obori metriku.
- Jaz je vrsta [[Promena raspodele podataka|promene raspodele podataka]]: politika radi na stanjima i prelazima koji se razlikuju od onih na kojima je učila.
- Rešenja su dopuna simulatora podacima iz stvarnog rada, nasumično variranje parametara simulatora tokom učenja (domain randomization), da politika ne zavisi od jedne pretpostavljene vrednosti, i postupno puštanje u rad uz [[Ljudski nadzor|ljudski nadzor]].
- Jaz se ne vidi u proveri u simulatoru. Otkriva se merenjem u stvarnoj okolini ili [[Evaluacija politike na istorijskim podacima|evaluacijom politike na istorijskim podacima]].
