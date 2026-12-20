---
tip: pojam
aliases: [inter-context conflict, knowledge conflict, sukob izvora]
izvor: "Xu, R. i dr. (2024). Knowledge Conflicts for LLMs: A Survey. EMNLP 2024, str. 8541-8565, odeljci 1 i 3 (inter-context conflict). https://doi.org/10.18653/v1/2024.emnlp-main.486"
---
# Konflikt između izvora (inter-context conflict)

## Definicija
Konflikt između izvora je [[Problem|problem]] u kome dva ili više izvora u [[Kontekst modela|kontekstu modela]], relevantnih za isti upit, za iste uslove daju različite tvrdnje ili vrednosti, a iz samih izvora ne sledi koja važi. Odgovor je [[Utemeljenost odgovora|utemeljen]] koju god vrednost model izabere, pa njegova ispravnost zavisi od tog izbora.

## Primer
Tehnolog u fabrici [[Orion Precizni Delovi]] traži nacrt radne instrukcije za glodanje kućišta od kaljenog čelika na CNC-07. Sistem za nacrte radnih instrukcija pronalazi katalog proizvođača glodala, po kome je za kaljeni čelik dozvoljena brzina rezanja do 80 m/min, i internu radnu instrukciju RI-112 iz 2022, koja za isto glodalo i isti čelik propisuje 60 m/min. Oba dokumenta su relevantna, a sistem nema pravilo koje od njih ima prednost. Model u nacrt upisuje 80 m/min iz kataloga i ne pominje RI-112. Nacrt je utemeljen i navodi ispravan izvor, ali odstupa od propisane fabričke prakse. Tehnolog razliku primećuje tek pri pregledu.

## Napomene
- Uzroci su netačne informacije, zastarele informacije (starija i novija revizija istog dokumenta) i različit opseg važenja: katalog daje gornju granicu za glodalo, a radna instrukcija vrednost za konkretnu mašinu i deo.
- Razrešava se pravilima koja zadaje organizacija, a ne model. Pravila se oslanjaju na autoritet izvora (odobrena interna instrukcija ima prednost, ali nikad iznad granice proizvođača), na njegovu aktuelnost (novija revizija ima prednost) i na njegovu pouzdanost (dokumentacija proizvođača ima prednost pred neproverenim dokumentom). Pravila mogu da se primene samo ako uz svaki [[Isečak dokumenta|isečak]] stoje vrsta dokumenta, revizija, datum i ko ga je odobrio.
- Kada pravilo ne razrešava konflikt, odgovor navodi obe vrednosti sa izvorima i odluku prepušta čoveku ([[Čovek u petlji|čovek u petlji]]). Odgovor ne bira ćutke jednu vrednost i ne pravi novu, na primer srednju vrednost.
- Razlika od [[Trovanje skupa dokumenata|trovanja skupa dokumenata]]: trovanje je jedan od uzroka konflikta, ali konflikt postoji i bez napadača. U primeru trovanja atest dobavljača i tabela proizvođača mašine su u konfliktu. Otrovan dokument koji nijedan drugi izvor ne osporava ne stvara konflikt.
- Ne obuhvata sukob izvora iz konteksta sa onim što je model naučio tokom treniranja (context-memory conflict).
- Javlja se i kod [[Dopuna generisanja pretraživanjem|dopune generisanja pretraživanjem]] i kod [[Agentsko pretraživanje|agentskog pretraživanja]]. Agentsko pretraživanje može da ga otkrije i dodatnom pretragom, na primer novije revizije dokumenta, ali bez pravila ga ne razrešava.
