---
tip: pojam
aliases: [semantic search, pretraga po značenju]
izvor: "OpenAI. Retrieval, odeljak Semantic search. https://developers.openai.com/api/docs/guides/retrieval; Karpukhin, V. i dr. (2020). Dense Passage Retrieval for Open-Domain Question Answering. EMNLP 2020. https://arxiv.org/abs/2004.04906"
---
# Semantička pretraga (semantic search)

## Definicija
Semantička pretraga je [[Analiza sadržaja|analiza sadržaja]] koja upit i svaki dokument ili [[Isečak dokumenta|isečak]] iz skupa predstavlja numeričkim zapisom (vektorom), izračunatim tako da tekstovi sličnog značenja dobiju bliske zapise, i vraća one čiji su zapisi najbliži zapisu upita, i onda kada sa upitom nemaju zajedničkih reči.

## Primer
Tehnolog u fabrici [[Orion Precizni Delovi]] traži uputstvo za „podmazivanje vretena”, a dokumentacija proizvođača piše „lubrikacija ležajeva glavnog vretena”. Pretraga po ključnim rečima vraća samo dokumente u kojima se pominje vreteno, bez obzira na podmazivanje, a semantička pretraga vraća odeljak o lubrikaciji, jer su zapisi upita i tog odeljka bliski.

## Napomene
- Pretraga po ključnim rečima poredi reči upita i dokumenta, a semantička pretraga njihove zapise, koji značenje odražavaju samo približno. Zato se u praksi često kombinuju (hibridna pretraga).
- Najčešće se izvršava nad vektorskom bazom, koja uz svaki isečak čuva njegov vektor i na upit vraća isečke čiji su vektori najbliži vektoru upita. Kako vektor nastaje je crna kutija.
- Bliskost zapisa nije ni istovetnost značenja ni relevantnost. Sistem rečenice „vreteno treba zameniti” i „vreteno ne treba zameniti” procenjuje kao vrlo bliske, iako im je značenje suprotno. Kada tehnolog traži instrukcije za nalog N-2417, semantička pretraga vraća i dokumente za nalog N-2420, jer su oznake slične po obliku, a pretraga po ključnim rečima samo one za N-2417.
- Kvalitet pretrage meri se [[Odziv|odzivom]] i [[Preciznost|preciznošću]] pretraživanja. Primer je [[Isečak dokumenta|isečak dokumenta]], a pojava je to da je isečak relevantan za upit, odnosno da sadrži informaciju potrebnu za odgovor. Ako u tehničkoj dokumentaciji Oriona šest isečaka opisuje obradu kućišta na CNC-07, a pretraga vrati pet isečaka, od kojih su četiri među tih šest, odziv je 4/6, oko 67%, a preciznost 4/5, odnosno 80%. Referentnu istinu čine procene relevantnosti koje daje čovek, na primer tehnolog, pa je slabija nego nalaz biopsije kod detekcije. Nerelevantni isečci troše kontekstni prozor i mogu da navedu model na pogrešan odgovor.
