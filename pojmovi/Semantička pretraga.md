---
tip: pojam
aliases: [semantic search, pretraga po značenju]
izvor: "OpenAI. Retrieval, odeljak Semantic search. https://developers.openai.com/api/docs/guides/retrieval; Karpukhin, V. i dr. (2020). Dense Passage Retrieval for Open-Domain Question Answering. EMNLP 2020. https://arxiv.org/abs/2004.04906"
---
# Semantička pretraga (semantic search)

## Definicija
Semantička pretraga je [[Analiza sadržaja|analiza sadržaja]] koja za dati upit procenjuje koliko je svaki dokument ili [[Isečak dokumenta|isečak]] iz skupa po značenju blizak upitu i vraća najbliže, i onda kada sa upitom nema zajedničkih reči.

## Primer
Tehnolog u fabrici [[Orion Precizni Delovi]] traži uputstvo za „podmazivanje vretena”, a dokumentacija proizvođača piše „lubrikacija ležajeva glavnog vretena”. Pretraga po ključnim rečima vraća samo dokumente u kojima se pominje vreteno, bez obzira na podmazivanje, a semantička pretraga vraća odeljak o lubrikaciji. Obrnuto, kada tehnolog traži instrukcije za nalog N-2417, semantička pretraga vraća i dokumente za N-2420, jer su oznake slične, a pretraga po ključnim rečima samo one za N-2417.

## Napomene
- Pretraga po ključnim rečima poredi reči upita i dokumenta, a semantička pretraga njihovo značenje. Zato se u praksi često kombinuju (hibridna pretraga).
- Najčešće se izvršava nad vektorskom bazom, koja uz svaki isečak čuva njegov numerički zapis (vektor) i na upit vraća isečke čiji su vektori najbliži vektoru upita. Kako vektor nastaje je crna kutija.
- Bliskost po značenju nije relevantnost: rečenice „vreteno treba zameniti” i „vreteno ne treba zameniti” su po značenju vrlo bliske.
- Kvalitet pretrage meri se [[Odziv|odzivom]] i [[Preciznost|preciznošću]] pretraživanja. Primer je [[Isečak dokumenta|isečak dokumenta]], a pojava je to da je isečak relevantan za upit. Ako u tehničkoj dokumentaciji Oriona šest isečaka opisuje obradu kućišta na CNC-07, a pretraga vrati pet isečaka, od kojih su četiri među tih šest, odziv je 4/6, oko 67%, a preciznost 4/5, odnosno 80%. Referentnu istinu čine procene relevantnosti koje daje čovek, na primer tehnolog, pa je slabija nego nalaz biopsije kod detekcije. Nerelevantni isečci troše kontekstni prozor i mogu da navedu model na pogrešan odgovor.
