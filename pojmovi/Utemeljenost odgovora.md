---
tip: pojam
aliases: [groundedness, faithfulness]
izvor: "Es, S., James, J., Espinosa-Anke, L., Schockaert, S. (2024). RAGAS: Automated Evaluation of Retrieval Augmented Generation. Proceedings of EACL 2024: System Demonstrations, str. 150-158, odeljak 3 (Faithfulness). https://doi.org/10.18653/v1/2024.eacl-demo.16; Rashkin, H. i dr. (2023). Measuring Attribution in Natural Language Generation Models. Computational Linguistics 49(4), 777-840. https://doi.org/10.1162/coli_a_00486"
---
# Utemeljenost odgovora (groundedness)

## Definicija
Utemeljenost odgovora je [[Metrika uspeha|metrika uspeha]] generisanog odgovora: udeo tvrdnji u odgovoru koje se mogu izvesti iz izvora datih modelu u [[Kontekst modela|kontekstu modela]], odnosno iz pronađenih [[Isečak dokumenta|isečaka]] i [[Rezultat alata|rezultata alata]].

## Primer
Nacrt radne instrukcije u fabrici [[Orion Precizni Delovi]] sadrži deset tvrdnji o obradi kućišta na CNC-07: alat, stezanje, brzinu obrade, posmak i druge parametre. Devet tvrdnji može se izvesti iz isečaka tehničke dokumentacije koje je pretraga dodala u kontekst, a brzina obrade ne može, jer nije ni u jednom isečku. Utemeljenost nacrta je 9/10, odnosno 90%, a neutemeljena brzina obrade je [[Halucinacija|halucinacija]].

## Napomene
- Utemeljenost poredi odgovor sa izvorima iz konteksta, a činjenična ispravnost sa stvarnim stanjem. Nacrt zasnovan na otrovanom atestu ([[Trovanje skupa dokumenata|trovanje skupa dokumenata]]) je utemeljen, a netačan. Tačan podatak koji model zna iz treniranja, a za koji nema izvora u kontekstu, je ispravan, ali nije utemeljen.
- Neutemeljena tvrdnja je mesto gde je moguća halucinacija, ali nije svaka neutemeljena tvrdnja netačna.
- Meri se tako što se odgovor razloži na tvrdnje, pa se za svaku proverava da li sledi iz konteksta. Oba koraka u praksi često radi [[Veliki jezički model kao evaluator|veliki jezički model kao evaluator]], pa je i sama vrednost procena sa greškom.
- Ne meri da li navedeni izvor zaista potkrepljuje tvrdnju uz koju je naveden. To meri [[Ispravnost atribucije|ispravnost atribucije]].
- Kada izvori u kontekstu protivreče jedni drugima ([[Konflikt između izvora|konflikt između izvora]]), odgovor je utemeljen koju god vrednost model izabere.
- Kvalitet pretraživanja koje prethodi generisanju meri se [[Odziv|odzivom]] i [[Preciznost|preciznošću]] pretraživanja.
