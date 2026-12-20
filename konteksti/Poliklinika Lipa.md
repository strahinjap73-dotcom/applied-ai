---
tip: kontekst
uloga: sekundarni
---
# Poliklinika Lipa

Poliklinika Lipa je izmišljena privatna poliklinika (oko 40 zaposlenih) sa radiologijom, laboratorijom i ordinacijama opšte prakse. Koristi se kao sekundarni kontekst za primere koje fabrika ne pokriva dobro: detekciju bolesti, medicinsko odlučivanje, ljudski nadzor, epidemiološko prognoziranje i privatnost zdravstvenih podataka tamo gde greška ima ozbiljne posledice. Sve brojke u primerima su izmišljene.

## Elementi

### Sistemi
- **Sistem za medicinske snimke**: čuva rendgenske snimke grudnog koša i druge snimke.
- **Laboratorijski informacioni sistem**: nalazi krvi i drugih analiza.
- **Elektronski karton pacijenta**.
- **Sistem za analizu snimaka**: nad sistemom za medicinske snimke. Na rendgenskim snimcima grudnog koša označava sumnjiva mesta, procenjuje verovatnoću da je uočeni čvor maligni i procenjuje hitnost snimaka. Nalaz postavlja radiolog (autor: Miloš, runda 3).
- **Sistem za podršku kliničkom odlučivanju**: deo elektronskog kartona. Pravila upozoravaju na interakcije lekova i alergije pri propisivanju terapije. Model iz radiološkog nalaza i podataka pacijenta procenjuje verovatnoću da je plućni čvor otkriven na sistematskom pregledu maligni i predlaže upućivanje na CT u bolnicu ili kontrolni snimak za tri meseca.
- **Sistem za prognoziranje aktivnosti gripa**: sistem regionalne epidemiološke službe koji iz agregiranih epidemioloških podataka i podataka o mobilnosti stanovništva formira prognoze nedeljnog broja prijavljenih slučajeva gripa po geografskim područjima, uz iskazivanje neizvesnosti.
- **Asistent za kliničke smernice**: na pitanje lekara odgovara iz zbirke kliničkih smernica i elektronskog kartona pacijenta i uz svaku tvrdnju navodi dokument i odeljak iz kog je preuzeta. Ne bira akciju: preporuku daje sistem za podršku kliničkom odlučivanju, a odluku donosi lekar. Uveden je u dve faze: prvo kao dopuna generisanja pretraživanjem u unapred zadatim koracima, u kojoj program za svako pitanje jednom pretraži zbirku smernica i isečke kartona, a sada kao AI agent koji pretražuje agentski i sam bira pretrage i alate. Koristi model otvorenih težina na serveru poliklinike.
- **Vektorska baza na serveru poliklinike**: čuva isečke zbirke kliničkih smernica. U prvoj fazi asistenta čuvala je i isečke kartona svih pacijenata, bez podatka o tome koji lekar sme da ih vidi. Od druge faze asistent kartone čita preko alata elektronskog kartona, sa ovlašćenjima lekara koji pita.

### Podaci
- Snimci i nalazi pacijenata.
- Istorija bolesti i terapije.
- Referentne oznake za snimke: konsenzus dvojice radiologa, a za sumnjive čvorove nalaz biopsije (autor: Miloš, runda 3).
- Agregirani nedeljni brojevi prijavljenih slučajeva gripa po geografskim područjima i nedelji dijagnoze, sa istorijskim verzijama izveštaja i vremenom njihove dostupnosti.
- Agregirani podaci o kretanju stanovništva između geografskih područja. Za kontrolisanu proveru privatnosti razmatraju se sintetički individualni lokacijski zapisi.
- Zbirka kliničkih smernica: nacionalni vodiči, interni protokoli poliklinike i fascikla „Stručni materijali”, u koju lekari dodaju PDF dokumente sa kongresa i stručnih sajtova. Podeljena je na isečke i smeštena u vektorsku bazu (autor: Mihajlo, runda 4).

### Ljudi i uloge
- Radiolog.
- Lekar opšte prakse.
- Laborant.
- Pacijent.
- Epidemiolog u regionalnoj epidemiološkoj službi.
- Rukovodilac poliklinike.

### Procesi
- Snimanje i očitavanje snimaka.
- Postavljanje dijagnoze i izbor terapije.
- Sistematski pregled radnika sa rendgenskim snimkom grudnog koša (autor: Miloš, runda 3).
- Dostavljanje epidemioloških podataka regionalnoj epidemiološkoj službi, koja ih objedinjuje sa podacima drugih ustanova.
- Prognoziranje aktivnosti gripa i korišćenje prognoza kao jednog od ulaza pri planiranju termina za preglede i zdravstvenih kapaciteta poliklinike.

### Pravila i ograničenja
- Lekar u elektronskom kartonu vidi samo kartone svojih pacijenata (autor: Mihajlo, runda 4).
- Zdravstveni podaci ne napuštaju polikliniku, osim ka obrađivaču sa kojim poliklinika ima ugovor o obradi. Sa pružaocem velikih jezičkih modela u oblaku takav ugovor ne postoji (autor: Mihajlo, runda 4).

### Spoljni subjekti
- Zdravstveno osiguranje.
- Bolnica kojoj se upućuju teži slučajevi.
- Druge zdravstvene ustanove, sa drugim aparatima, na čijim se snimcima sistem za analizu snimaka proverava pre uvođenja (autor: Miloš, runda 3).
- Regionalna epidemiološka služba koja prikuplja podatke od više zdravstvenih ustanova, formira prognoze i dostavlja ih poliklinici.
- Pružalac velikih jezičkih modela u oblaku, koji nudi jezičke modele, izračunavanje vektora i vektorsku bazu kao uslugu, kao i izvršavanje u atestiranom okruženju (poverljivo računarstvo). Poliklinika sa njim nema ugovor o obradi (autor: Mihajlo, runda 4).

## Sekundarni primeri
Primeri iz medicine za beleške čiji primer ne staje u Orion. Autor beleške ga ovde dodaje i na njega upućuje iz beleške.
- Generisanje sadržaja: nacrt otpusne liste za pacijenta, sintetički podaci pacijenata (autor: Sava, iz PR-a #2).
- Ljudski nadzor: lekar pregleda i potvrđuje nalaz pre nego što se saopšti pacijentu (autor: Sava, iz PR-a #2).
- Analiza sadržaja: detekcija bolesti na rendgenskom snimku grudnog koša (autor: Milica, ako joj zatreba).
- Odlučivanje: sistem za podršku kliničkom odlučivanju i problemi lekara koji radi uz njega, na primeru pacijenta sa plućnim čvorom sa sistematskog pregleda (autor: Vuk, runda 3).
- Analiza sadržaja: prostorno-vremensko prognoziranje aktivnosti gripa korišćenjem grafovskih neuronskih mreža, pouzdanost i privatnost epidemioloških podataka i evaluacija prognoza (autor: Bojan, runda 3).
- Analiza sadržaja: računarski potpomognuta detekcija, dijagnoza i trijaža snimaka, metrike detekcije (osetljivost, specifičnost, radna tačka) i spoljašnja validacija, na primeru sistematskog pregleda radnika (autor: Miloš, runda 3).
- Generisanje sadržaja uz pretraživanje: bezbednost zdravstvenih podataka pri pretraživanju (izlaganje podataka spoljnom pružaocu, model otvorenih težina, poverljivo računarstvo). Scenario: radiolog je na sistematskom pregledu potvrdio solidni plućni čvor od 7 mm kod pacijenta od 58 godina koji puši, a sistem za podršku kliničkom odlučivanju predložio je kontrolni snimak za tri meseca. Pre nego što prihvati preporuku, lekar opšte prakse pita asistenta za kliničke smernice šta smernice preporučuju za ovog pacijenta. Asistent odgovara uz navođenje izvora, a odluku donosi lekar. Važe oba pravila iz odeljka Pravila i ograničenja (autor: Mihajlo, runda 4).
