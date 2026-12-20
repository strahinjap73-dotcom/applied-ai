---
tip: pojam
aliases: [chunk, odlomak, passage]
izvor: "Nije pronađen izvor sa definicijom. Pojam opisuju Gao, Y. i dr. (2023). Retrieval-Augmented Generation for Large Language Models: A Survey. arXiv:2312.10997, odeljci II-A (Indexing) i III-B1 (Chunking Strategy); Anthropic (2024). Introducing Contextual Retrieval. https://www.anthropic.com/news/contextual-retrieval"
---
# Isečak dokumenta (chunk)

## Definicija
Isečak dokumenta je deo dokumenta ograničene dužine, nastao deljenjem dokumenata pri pripremi indeksa, koji pretraga vraća kao jedan rezultat. Vezan je za [[Ulaz|ulaz]]: pronađeni isečak se kao celina dodaje u [[Kontekst modela|kontekst modela]].

## Primer
Uputstvo proizvođača za mašinu CNC-07 u fabrici [[Orion Precizni Delovi]] ima 120 strana. Pri pripremi indeksa podeljeno je po odeljcima na isečke od najviše oko 400 tokena. Jedan isečak je odeljak 4.2 „Zamena vretena”, sa šest koraka i momentom pritezanja. Kada tehnolog traži nacrt instrukcije za zamenu vretena, pretraga vraća taj isečak, a ne celo uputstvo. U kontekst modela ulazi samo tih 400 tokena, uz oznaku „Uputstvo CNC-07, odeljak 4.2”, po kojoj nacrt navodi izvor.

## Napomene
- Dokumenti se dele na isečke jer kontekstni prozor modela ne prima cele zbirke dokumenata. Veći isečak nosi više okolnog teksta, ali i više nevažnog. Manji isečak je usmereniji, ali može da izgubi ono što ga čini razumljivim: ako naslov tabele „Tvrdi čelik” ostane u jednom isečku, a redovi tabele u sledećem, pretraga vrati redove bez naslova. Anthropic (2024) predlaže da se svakom isečku pri pripremi doda kratak opis njegovog mesta u dokumentu (contextual retrieval).
- Isečak je i jedinica navođenja izvora: odgovor upućuje na dokument i odeljak iz kog je isečak.
- Način deljenja (po broju tokena ili po odeljcima dokumenta) bira se pri izradi sistema. To nije unutrašnjost modela.
