---
tip: pojam
aliases: [citation precision, atribucija izvora, source attribution]
izvor: "Liu, N. F., Zhang, T., Liang, P. (2023). Evaluating Verifiability in Generative Search Engines. Findings of EMNLP 2023, str. 7001-7025 (citation precision i citation recall). https://aclanthology.org/2023.findings-emnlp.467; Gao, T., Yen, H., Yu, J., Chen, D. (2023). Enabling Large Language Models to Generate Text with Citations. EMNLP 2023. https://aclanthology.org/2023.emnlp-main.398"
---
# Ispravnost atribucije (citation precision)

## Definicija
Ispravnost atribucije je [[Metrika uspeha|metrika uspeha]] generisanog odgovora koji uz tvrdnje navodi izvore (atribucija izvora): udeo navedenih izvora koji potkrepljuju tvrdnju uz koju su navedeni. Izvor potkrepljuje tvrdnju ako se tvrdnja može izvesti iz njega.

## Primer
Nacrt radne instrukcije za zamenu vretena u fabrici [[Orion Precizni Delovi]] ima pet tvrdnji, i uz svaku je naveden izvor. Uz tvrdnju „Pre zamene mašina se isključuje i zaključava” stoji „Uputstvo CNC-07, odeljak 4.2”, ali odeljak 4.2 to ne kaže. Tvrdnja je preuzeta iz [[Isečak dokumenta|isečka]] interne instrukcije za bezbedan rad, koji je takođe bio u [[Kontekst modela|kontekstu modela]]. Ostala četiri navoda su ispravna. Ispravnost atribucije je 4/5, odnosno 80%, iako je nacrt potpuno [[Utemeljenost odgovora|utemeljen]].

## Napomene
- Razlika od utemeljenosti odgovora: utemeljenost proverava da li tvrdnja sledi iz bilo kog izvora u kontekstu, a ispravnost atribucije da li sledi iz izvora koji je naveden uz nju. Razlika je bitna jer čovek odgovor proverava tako što otvori navedeni izvor. Tehnolog koji otvori odeljak 4.2 ne nalazi tvrdnju i ne zna odakle je.
- Ne govori ništa o tvrdnjama bez navoda: odgovor sa samo jednim, ispravnim navodom ima ispravnost atribucije 100%. Zato se dopunjuje udelom tvrdnji koje navedeni izvori potkrepljuju (citation recall). Liu i dr. (2023) su kod četiri generativna pretraživača našli da je 51,5% rečenica potpuno potkrepljeno navodima i da 74,5% navoda potkrepljuje rečenicu uz koju stoji.
- Meri se tako što se za svaki par tvrdnje i navedenog izvora proverava da li tvrdnja sledi iz izvora. To u praksi često radi [[Veliki jezički model kao evaluator|veliki jezički model kao evaluator]], pa je i sama vrednost procena sa greškom.
- Ispravan navod ne znači da je tvrdnja tačna: ako je navedeni izvor otrovan ([[Trovanje skupa dokumenata|trovanje skupa dokumenata]]), atribucija je ispravna, a tvrdnja netačna.
