---
tip: pojam
aliases: [agentic search, agentic retrieval, agentic RAG, agentska pretraga]
izvor: "Anthropic (2025). Effective context engineering for AI agents, odeljak Context retrieval and agentic search. https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents; Singh, A. i dr. (2025). Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG. arXiv:2501.09136. https://arxiv.org/abs/2501.09136"
---
# Agentsko pretraživanje (agentic search)

## Definicija
Agentsko pretraživanje je [[Rešenje|rešenje]] za [[Generisanje sadržaja|generisanje sadržaja]] u kome [[AI agent]] po potrebi tokom rada sam bira da li će, kada, šta i kojim [[Alat|alatom]] da traži, na osnovu [[Rezultat alata|rezultata]] prethodnih koraka.

## Primer
U drugoj fazi sistem za nacrte radnih instrukcija u fabrici [[Orion Precizni Delovi]] radi kao AI agent. Tehnolog traži nacrt instrukcije za obradu kućišta od kaljenog čelika na CNC-07. Agent semantički pretraži tehničku dokumentaciju i dobije isečak sa tabelom dozvoljenih brzina obrade za CNC-07. Ispod tabele je fusnota „Za kaljeni čelik vidi tabelu 7”. Agent zato sam pokreće novu pretragu, ovaj put po ključnim rečima „tabela 7”, jer traži tačno taj dokument, a ne sličan. U tabeli 7 nalazi niže brzine za kaljeni čelik i upisuje ih u nacrt. U prvoj fazi, kao [[Dopuna generisanja pretraživanjem|dopuna generisanja pretraživanjem]] u kojoj program pretražuje u unapred zadatim koracima, sistem bi stao na prvom isečku: fusnota bi stigla u kontekst modela, ali niko ne bi potražio tabelu 7, pa bi nacrt naveo brzine za nekaljeni čelik.

## Napomene
- Preklapa se sa dopunom generisanja pretraživanjem, ali se s njom ne poklapa. Kada agent traži u zadatom skupu dokumenata, kao u primeru, radi se o oba pojma, a literatura to zove agentic RAG. Kada agent ne traži u skupu dokumenata, na primer kada čita senzorska očitavanja preko alata, to nije dopuna generisanja pretraživanjem. Dopuna generisanja pretraživanjem u kojoj kada i šta se traži bira program nije agentsko pretraživanje.
- Pretraživanje je agentsko i kada agent odluči da traži samo jednom ili nijednom, jer to bira model, a ne program.
- Agent kombinuje više načina traženja: [[Semantička pretraga|semantičku pretragu]], pretragu po ključnim rečima i čitanje zapisa preko alata (Anthropic kao primer navodi alate glob i grep u Claude Code).
- Uvodi nove probleme: [[Prekomerno izlaganje resursa|prekomerno izlaganje resursa]], [[Petlja bez napretka|petlju bez napretka]] i trošak tokena koji se ne zna unapred.
- Pozivi alata treba da se izvršavaju sa ovlašćenjima korisnika koji pita. Inače agentsko pretraživanje dovodi do [[Neovlašćeno pronalaženje|neovlašćenog pronalaženja]].
- Literatura agenta u ovoj ulozi često zove autonomnim. Baza to ne čini, jer cilj agentu zadaje čovek.
