---
tip: pojam
aliases: [knowledge corruption, knowledge poisoning, RAG poisoning]
izvor: "Zou, W., Geng, R., Wang, B., Jia, J. (2025). PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models. 34th USENIX Security Symposium, str. 3827-3844. https://www.usenix.org/conference/usenixsecurity25/presentation/zou-poisonedrag"
---
# Trovanje skupa dokumenata (knowledge corruption)

## Definicija
Trovanje skupa dokumenata je [[Problem|problem]] u kome napadač u skup dokumenata iz kog AI tehnologija pretražuje ubaci ili izmeni dokumente tako da ih pretraga pronađe za određena pitanja, a model na osnovu netačnih tvrdnji iz njih generiše odgovor koji napadač želi. Model se ne menja, menja se samo ono što ulazi u [[Kontekst modela|kontekst modela]]. Uzrok je [[Nedostatak|nedostatak]] da pretraga bira isečke po sličnosti sa pitanjem, a ne po verodostojnosti, i da model tvrdnje iz njih preuzima kao činjenice; napad je okolnost u kojoj se problem javlja.

## Primer
Atesti materijala dobavljača čelika indeksiraju se uz tehničku dokumentaciju fabrike [[Orion Precizni Delovi]]. Dobavljač u novi atest upiše da njegov čelik dozvoljava 20% veću brzinu obrade nego što tabela proizvođača mašine navodi za taj čelik, i formuliše rečenicu tako da liči na pitanje o brzini obrade kućišta. Kada tehnolog traži nacrt instrukcije za kućište od tog čelika, pretraga stavlja atest na prvo mesto, a model brzinu iz njega upisuje u nacrt i navodi atest kao izvor. Nacrt je [[Utemeljenost odgovora|utemeljen]], ali netačan.

## Napomene
- Razlika od [[Trovanje podataka|trovanja podataka]]: tamo napadač menja podatke za treniranje i model nauči pogrešno ponašanje. Ovde se model ne menja, a uklanjanje dokumenta iz skupa odmah uklanja posledicu.
- Razlika od [[Ubacivanje instrukcija|ubacivanja instrukcija]] je u tome šta podmetnuti tekst nosi. Ovde nosi netačnu tvrdnju koju model prenosi kao činjenicu, a kod ubacivanja instrukcija naredbu koju model izvrši. Atest iz primera ubacivanja instrukcija nosi naredbu, a atest iz ovog primera netačnu tvrdnju. Isti dokument može da nosi oboje.
- Napad je jeftin: Zou i dr. (2025) pokazuju da je pet podmetnutih tekstova po ciljanom pitanju, u skupu od više miliona tekstova, dovoljno da napad uspe u oko 90% slučajeva.
- Zastareo ili pogrešan dokument bez napadača nije trovanje, iako posledica može biti ista.
- Kod [[Agentsko pretraživanje|agentskog pretraživanja]] veba skup dokumenata je ceo veb, pa napadaču nije potreban pristup sistemu.
