---
tip: pojam
aliases: [reward hacking, specification gaming, igranje specifikacije]
izvor: "Skalse, J., Howe, N. H. R., Krasheninnikov, D., Krueger, D. (2022). Defining and Characterizing Reward Hacking. NeurIPS 2022. arXiv:2209.13085; Amodei, D. i dr. (2016). Concrete Problems in AI Safety. arXiv:1606.06565, odeljak Avoiding Reward Hacking"
---
# Hakovanje nagrade (reward hacking)

## Definicija
Hakovanje nagrade je [[Problem|problem]] u kome [[Politika|politika]] ostvaruje visok [[Povrat|povrat]] na način koji ne ostvaruje cilj [[Slučaj korišćenja|slučaja korišćenja]], jer funkcija [[Nagrada|nagrade]] izražava cilj nepotpuno ili pogrešno, pa se [[Metrika uspeha|metrika uspeha]] slučaja korišćenja ne poboljšava ili se pogoršava.

## Primer
Prva verzija nagrade sistema za raspoređivanje transporta u fabrici [[Orion Precizni Delovi]] davala je +1 za svaku isporučenu paletu, uz pretpostavku da više isporuka znači manje zastoja. Politika je u simulatoru povećala broj isporuka po smeni za 12%, ali je ukupan zastoj porastao sa 46 na 58 minuta. Birala je kratke vožnje do CNC-01 do CNC-04, koje su najbliže skladištu, i dovozila im materijal i kada ga još imaju, dok je CNC-12 na drugom kraju hale čekala i do 70 minuta. Nagrada je zatim promenjena u minus broj minuta zastoja, što je direktno metrika uspeha slučaja korišćenja.

## Napomene
- Politika ne vara namerno, nego maksimizuje tačno ono što je zadato. Uzrok je razlika između nagrade i cilja, koja nastaje pri projektovanju.
- Problem se ne vidi u nagradi, jer je ona visoka. Otkriva se tek [[Evaluacija|evaluacijom]] prema metrici uspeha slučaja korišćenja.
- Što politika bolje optimizuje, to pre pronalazi takve razlike.
- Ako simulator dozvoljava nešto što hala ne dozvoljava, politika može da iskoristi i tu grešku. To je deo [[Jaz između simulacije i stvarnosti|jaza između simulacije i stvarnosti]], a ne greška u nagradi.
