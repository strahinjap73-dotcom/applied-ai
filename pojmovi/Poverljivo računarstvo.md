---
tip: pojam
aliases: [confidential computing, poverljiva obrada podataka]
izvor: "Confidential Computing Consortium, definicija preneta u: Microsoft Learn. Azure Confidential Computing Overview. https://learn.microsoft.com/en-us/azure/confidential-computing/overview; Anthropic (2025). Confidential Inference via Trusted Virtual Machines. https://www.anthropic.com/research/confidential-inference-trusted-vms"
---
# Poverljivo računarstvo (confidential computing)

## Definicija
Poverljivo računarstvo je [[Rešenje|rešenje]] za [[Izlaganje podataka spoljnom pružaocu|izlaganje podataka spoljnom pružaocu]] u kome se podaci štite i dok ih pružalac obrađuje: obrada se izvršava u hardverski izolovanom okruženju (okruženje za pouzdano izvršavanje, trusted execution environment, TEE) kome ni operater infrastrukture ne može da pristupi, a koje pre prijema podataka kriptografski dokazuje koji se program u njemu izvršava (atestacija).

## Primer
Lekari u [[Poliklinika Lipa|Poliklinici Lipa]] se žale da [[Model otvorenih težina|model otvorenih težina]] na serveru poliklinike slabo odgovara na složena pitanja. Pružalac velikih jezičkih modela u oblaku nudi izvršavanje u atestiranom okruženju. Pre svakog slanja klijent poliklinike proverava atestaciju, odnosno da se u okruženju izvršava program koji je poliklinika odobrila, i tek tada šalje šifrovane isečke kartona, koji se dešifruju samo unutar tog okruženja. Rukovodilac poliklinike ipak ne odobrava prelazak dok se ne potpiše ugovor o obradi, jer pružalac i dalje obrađuje zdravstvene podatke, iako ne može da ih pročita.

## Napomene
- Organizaciji vraća deo tehničke kontrole koju gubi slanjem podataka pružaocu: atestacijom sama proverava koji program obrađuje podatke, a pružalac ne može da ih pročita. Ne zamenjuje ugovor o obradi, koji daje pravnu kontrolu, i ne menja to što je pružalac obrađivač.
- Štiti podatke tokom obrade. U prenosu i pri čuvanju štiti ih šifrovanje.
- Poverenje se prenosi na proizvođača hardvera i na proveru atestacije. Napadi bočnim kanalima na takva okruženja su poznati.
- Ne rešava [[Neovlašćeno pronalaženje|neovlašćeno pronalaženje]], jer štiti podatke od pružaoca, a ne od korisnika sistema bez ovlašćenja.
