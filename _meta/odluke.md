---
tip: odluke
---
# Odluke

## Pretpostavljeni pojmovi
Pojmovi koje publika zna bez definisanja. Nemaju belešku i ne linkuju se. Ne otvaraju se ponovo osim na zahtev studenta.

- aplikacija, baza podataka, API
- verovatnoća, raspodela verovatnoće, očekivana vrednost
- model (mašinskog učenja), podaci, skup podataka, treniranje, testiranje
- nadgledano, nenadgledano i polunadgledano učenje, obeleženi i neobeleženi podaci
- objekat, obrazac, privatnost, ulaz i izlaz (u opštem smislu)
- alat (tool), token, protokol, klijent i server
- graf, čvor grafa i grana grafa (u opštem smislu; Prostorno-vremenski graf i Mreža mobilnosti imaju svoje beleške)
- dokument, indeks, vektor i relevantnost, u značenju iz odluke 2026-12-18

## Promene konvencija
- 2026-11-09: **Vrste AI tehnologije** se određuju po izlazu: sadržaj, procena svojstva ulaza, izbor akcije. Jedan sistem može biti više vrsta.
- 2026-11-09: **AI tehnologija** ima šire značenje i obuhvata i optimizaciju i pravila. Sintagma "AI rešenje" se ne koristi, piše se "AI tehnologija".
- 2026-11-09: **Crna kutija.** Unutrašnjost modela ne opisujemo, opisujemo ulaz, izlaz i karakteristike.
- 2026-11-09: **Nedostatak** je vrsta Karakteristike. **Ograničenje** je uslov slučaja korišćenja. Engleski *limitation* se ne prevodi kao "ograničenje".
- 2026-11-09: **Odluka** znači samo izbor akcije. Rezultat detekcije ili predikcije nije odluka.
- 2026-11-09: **Jedan zajednički kontekst.** Svi primeri u svim beleškama su u primarnom kontekstu Orion. Poliklinika Lipa je sekundarni kontekst, samo za primere koji ne staju u Orion. Novi slučaj korišćenja se dodaje u odeljak "Slučajevi korišćenja" u Orionu, ne pravi se novi kontekst.
- 2026-11-09: **Kontekst** znači kontekst iz `konteksti/`. Za ulaz modela piše se **Kontekst modela**, a njegova granica je kontekstni prozor.
- 2026-11-09: **Problem** u bazi znači Problem sa profesorove table. Naslov u konfiguraciji je "Odredišni problem".
- 2026-11-09: **Rešenje** je čvor sa table, alias "mera ublažavanja".
- 2026-11-09: **Tačnost** je metrika klasifikacije. Za generisani sadržaj piše se **činjenična ispravnost** (srpski termin nije ustaljen, dogovoriti).
- 2026-11-09: **Raspodela**, ne "distribucija". "Drift" je alias Promene raspodele podataka.
- 2026-11-09: **Upozorenje**, ne "uzbuna" ni "alarm". Zamor od upozorenja (alarm fatigue).
- 2026-11-09: **Greška rekonstrukcije** je skor autoenkodera, ne Greška iz osnove. Dok je crna kutija, ne meša se.
- 2026-11-09: **Nivoi** (krovni, vrste, sidra) umesto slojeva. Slojevi Temelj, Jezgro i Front se ukidaju.
- 2026-11-09: **Rod u prvoj rečenici** svake beleške, sa linkom na rod.
- 2026-11-09: Prag upozorenja (granica verovatnoće predikcije) i Prag odlučivanja (granica ocene detekcije) su dva različita pojma.
- 2026-11-14: **Rod pojma koji nije vrsta krovnog pojma.** Proširuje pravilo o rodu u prvoj rečenici. Ako pojam nije vrsta nijednog krovnog pojma, prva rečenica navodi pretpostavljeni rod i linkuje krovni pojam za koji je pojam vezan. Prvi slučaj je Model Context Protocol: rod je protokol, a vezan je za Ulaz.
- 2026-11-14: **Agentski tok rada** se koristi u užem smislu: putanju koraka unapred zadaje program, a ne model (Anthropic, 2024). Šira upotreba, u kojoj je agentski tok rada svaki višekoračni rad modela (Ng, 2024), pokriva i ono što baza zove AI agent.
- 2026-11-14: **AI agent** se ne naziva autonomnim. Bira korake, a cilj mu zadaje čovek. Po ISO/IEC 22989 (3.1.5) autonoman je sistem koji može da promeni i svoj cilj.
- 2026-11-14: Span se prevodi kao **korak**, a trace kao **trag**.
- 2026-11-14: **Model Context Protocol (MCP)** je vlastito ime i ne prevodi se.
- 2026-11-14: **Distribuirano** u nazivu Distribuirano praćenje znači "kroz više sistema". Nema veze sa raspodelom verovatnoće, pa ne krši konvenciju "raspodela, ne distribucija".
- 2026-11-14: **Pojmovi evaluacije iz teme Agentski AI sistemi** (Veliki jezički model kao evaluator, Praćenje potrošnje tokena, Analiza pojedinačnih koraka) imaju rod Evaluacija. Ulogu Rešenja, kada se primenjuju tokom rada, navode u napomenama, kao i provera izlaza kod Verifikacije i Validacije.
- 2026-11-15: **Istek vremena** (timeout), ne "vremensko ograničenje", jer je Ograničenje u bazi uslov slučaja korišćenja. Sam rok se piše opisno: zadati rok, rok za odgovor.
- 2026-11-25: **AI agent** se koristi u užem smislu: akcije bira veliki jezički model. Po ISO/IEC 22989 (3.1.1) agent je svaki sistem koji opaža okruženje i deluje radi cilja, pa i regulator ili program za šah, a takvi sistemi ovde nisu AI agenti.
- 2026-11-25: **Petlja bez napretka**, ne "beskonačna agentska petlja". Problem određuje izostanak napretka, a ne izostanak uslova zaustavljanja, a takva petlja se u praksi prekine spolja: uslovom zaustavljanja, ručno ili kada se potroše resursi. Stari naziv i *infinite loop* ostaju aliasi.
- 2026-12-07: **Problem** obuhvata i stanja koja proizlaze iz načina na koji je AI tehnologija povezana sa okruženjem, ljudima i podacima, kao i iz delovanja napadača (istek vremena alata, algoritamska averzija, kašnjenje u prijavljivanju, trovanje podataka). Definicija u `Problem.md` je proširena. Zatvara pitanje o posebnoj vrsti Problema. Ako se pokaže potreba, vrsta se uvodi naknadno.
- 2026-12-07: **Odziv** (alias osetljivost, recall, sensitivity) i **Preciznost** (alias pozitivna prediktivna vrednost, PPV, precision) su glavni nazivi, jer su ustaljeni u mašinskom učenju i već se koriste u Orionu i arhitekturi. U medicinskim primerima piše se osetljivost i pozitivna prediktivna vrednost, a link vodi na ove beleške. **Specifičnost** je zasebna beleška.
- 2026-12-07: **Preporuka** sistema za podršku kliničkom odlučivanju je odluka sistema koja čeka odobrenje lekara (Čovek u petlji). **Upozorenje** je vrsta preporuke. Izvršena odluka je lekarova ako on preporuku odbaci i izabere drugu akciju.
- 2026-12-07: **Trijaža snimaka** je Analiza sadržaja: izlaz je procena hitnosti, a redosled čitanja određuje odluka radiologa ili pravilo liste čitanja. Ako bi sistem sam menjao redosled bez čoveka, taj korak bi bio Odlučivanje.
- 2026-12-07: **Referentna istina** za negativne slučajeve je slabija nego za pozitivne (pregled nije potvrda), pa odziv može biti precenjen.
- 2026-12-07: **Prognoza** je predikcija budućeg perioda i ima zasebnu belešku. Probabilistička i Prostorno-vremenska prognoza su njene vrste, a Procena trenutnog stanja se razlikuje po periodu na koji se odnosi.
- 2026-12-07: Alias "kalibrisano poverenje" (Odgovarajuće oslanjanje) nije Kalibracija modela. Prvo se odnosi na poverenje lekara, drugo na verovatnoće koje model iskazuje.
- 2026-12-09: **Graf, čvor grafa i grana grafa** su pretpostavljeni pojmovi, po predlogu Bojana. Mreža mobilnosti i Prostorno-vremenski graf su grafovske strukture koje služe kao Ulaz, a Grafovska neuronska mreža je model koji ih obrađuje.
- 2026-12-07: Beleške iz runde 3 su pregledane kao celina. Svi nazivi fajlova su u NFC obliku (tri fajla iz runde 2 su bila razložena).
- 2026-12-17: **Akcija** je pretpostavljen pojam: jedna od alternativa koje AI tehnologija vrste Odlučivanje može da izabere u datom trenutku, na primer vožnja vozila do mašine, odlazak na punjenje ili poziv alata. Odluka je izbor jedne akcije, pa je svaki korak politike jedna odluka. Akcija politike i akcija AI agenta razlikuju se po tome ko bira: kod politike naučeno ili ručno zadato pravilo, kod AI agenta veliki jezički model. Ciklus izbor akcije, rezultat, sledeća akcija isti je kao u agentskoj petlji, ali je agentska petlja karakteristika samo AI agenta.
- 2026-12-17: **Okolina, okruženje agenta i okruženje** su tri različita značenja. Okolina je environment iz učenja potkrepljivanjem (sistem na koji deluju akcije politike). Okruženje agenta je agent harness (program koji jezičkom modelu nudi alate i izvršava njihove pozive). Okruženje bez dodatka, kao u definiciji Problema, znači spoljne sisteme, ljude i podatke oko AI tehnologije i nije zaseban pojam. Hardverski izolovano okruženje (TEE, kod Poverljivog računarstva) je ustaljen prevod i nema veze sa okolinom.
- 2026-12-18: **Pojmovi pretraživanja bez sopstvene beleške**, po komentaru lovca na mrlje. Dokument je jedinica sadržaja u izvornom sistemu: fajl, stranica ili zapis, pa je i zapis u ERP sistemu dokument. Indeks je skup isečaka pripremljenih za pretragu. Vektor je numerički zapis teksta, a kako nastaje je crna kutija. Isečak je relevantan za upit ako sadrži informaciju potrebnu za odgovor, po proceni čoveka, i ta procena je referentna istina za odziv i preciznost pretraživanja.
- 2026-12-18: **Semantička pretraga meri bliskost vektora, a ne značenje.** Definicija kaže da se vraćaju dokumenti čiji su zapisi najbliži zapisu upita. Zapisi značenje odražavaju samo približno, pa su primer N-2417/N-2420 i rečenice „treba / ne treba zameniti” u napomenama, kao slabost.
- 2026-12-18: **Organizacija, ne "vlasnik podataka"**, u Izlaganju podataka spoljnom pružaocu i Poverljivom računarstvu. Za podatke o ličnosti organizacija je rukovalac, a pružalac obrađivač (u Lipi rukovalac je poliklinika). Baza ne koristi "rukovalac" u definiciji, jer problem važi i za podatke koji nisu podaci o ličnosti. Tehnička kontrola znači da organizacija tehničkim sredstvima sama sprovodi i proverava šta se dešava sa podacima (mesto obrade, šifrovanje, atestacija). Pravna kontrola znači da je pružalac ugovorom obavezan, a provera je moguća samo revizijom ili pred sudom.
- 2026-12-20: **Ispravnost atribucije** je zasebna Metrika uspeha (citation precision): udeo navedenih izvora koji potkrepljuju tvrdnju uz koju su navedeni. "Atribucija izvora" (navođenje izvora uz tvrdnju) definiše se u njoj i nema svoju belešku. Udeo potkrepljenih tvrdnji (citation recall) je u napomeni, jer se skoro poklapa sa Utemeljenošću odgovora. Primer je samo iz Oriona. U Utemeljenosti je uputnica na Rashkin i dr. (2023) zamenjena linkom, jer je njihova mera AIS bliža samoj utemeljenosti.
- 2026-12-20: **Konflikt između izvora** je Problem (inter-context conflict, Xu i dr. 2024). Sukob konteksta sa naučenim znanjem modela (context-memory conflict) nije obuhvaćen. Razrešavanje po autoritetu, aktuelnosti i pouzdanosti izvora, uz prepuštanje odluke čoveku kada pravilo ne razrešava konflikt, ostaje u napomenama, a ne kao zasebno Rešenje. Pravila razrešavanja su konvencija baze: Xu i dr. (2024) ih ne navode.

## Otvorena pitanja
- Srpski termin za "činjenična ispravnost" (factuality) nije ustaljen.
- Kardinalnost Problem i Slučaj korišćenja (N:M) sa table nije sigurna.
- Izvori za AI tehnologiju (OECD, EU AI Act čl. 3, ISO/IEC 22989), Rizik (NIST AI 100-1, ISO 31073), Neizvesnost i Ljudski nadzor treba proveriti pre upisa u `izvor`.
- Prag odlučivanja trenutno pokriva samo ocenu detekcije. Da li ga proširiti na verovatnoću predikcije ili ostaviti Prag upozorenja kao poseban pojam.
- Srpski termini za Nedovoljno otkrivanje slučajeva (under-ascertainment) i Procenu trenutnog stanja (nowcasting) nisu ustaljeni.
- Srpski termin za multi-agent system nije ustaljen: višeagentski ili multiagentski. Baza zasad koristi višeagentski.
- Obrazac orkestrator i izvršioci (orchestrator-workers) Anthropic (2024) svrstava u tokove rada, a po definiciji ove baze bliži je AI agentu, jer model sam deli zadatak.
- Validacija: Spoljašnja validacija (R3-P1) koristi reč za proveru na podacima druge ustanove, a arhitektura planira Validaciju kao vrstu Evaluacije uz razgraničenje od skupa za validaciju u mašinskom učenju. Razgraničiti pre pisanja beleške Validacija.
- Grafovska neuronska mreža: da li je sidro (opisani su ulaz i izlaz, kao kod Velikog jezičkog modela) ili crna kutija (kao arhitekture detektora).
- Ponovna identifikacija je Problem samo kada je neovlašćena. Odrediti rod.
- Računarski potpomognuta dijagnoza (R3-P1) i Sistem za podršku kliničkom odlučivanju (R3-P2) oba procenjuju malignost plućnog čvora. Da li CDSS koristi izlaz CADx kao ulaz ili su to dva sistema.
- Srpski termin za moralnu deformacionu zonu nije ustaljen. Izvor beleške Referentna istina treba proveriti (STARD 2015, formulacija).
