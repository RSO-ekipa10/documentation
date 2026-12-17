# 10. Večnajemništvo (multitenancy)

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ◐ storitve in baze narejene, nivo Kubernetes delno |

## Zahteva

Implementirajte večnajemniško arhitekturo.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Večnajemništvo na nivoju mikrostoritev | ✓ | najemnik iz žetona, preverjanje v vsaki storitvi |
| Večnajemništvo na nivoju podatkovne baze | ✓ | shema za vsakega najemnika v bazi vsake storitve |
| Večnajemništvo na nivoju Kubernetes | ◐ | skupne namestitve, NetworkPolicy; kvote in preizkus v gruči manjkajo |
| Delovanje z več najemniki | ✓ | dve organizaciji v lokalnem prikazu, ločeni trgi in krediti |

## Kaj smo naredili

Vse organizacije si delijo eno namestitev (en Deployment vsake storitve), njihovi podatki pa so ločeni v vsaki
storitvi in v vsaki bazi. Najemnik vedno pride iz preverjenega žetona, nikoli iz poti ali telesa zahteve.

## Kako deluje

**Nivo storitev.**
- Ob prijavi uporabnik izbere organizacijo. Keycloak v žeton zapiše natanko eno organizacijo in vlogo v njej
  ([24. IAM](24-iam-oauth2-oidc.md)).
- Vsaka storitev žeton preveri sama, iz njega vzame najemnika in vlogo ter preveri vlogo za vsako končno točko.
- Vir drugega najemnika storitev obravnava kot neobstoječ (`404`), zato nihče ne izve, ali obstaja.
- Najemnik je v vsakem dogodku (ovojnica in ime subjekta, `chance.<storitev>.<Dogodek>.<id najemnika>`), v vsaki
  vrstici dnevnika (`tenantId`) in v oznaki metrik.
- Skrbnik platforme lahko organizacijo začasno ustavi. V ustavljeni organizaciji ni mogoče kupovati delnic ali
  ustvarjati, odpirati, zapirati in razreševati trgov (`403 tenant_suspended`); branje, pologi in dvigi delujejo, da
  člani lahko kredite dvignejo. Storitve stanje izvejo iz dogodkov `TenantSuspended` in `TenantReactivated`.

**Nivo baze.** Vsaka baza ima shemo `shared` in eno shemo za vsakega najemnika, `tenant_<32 šestnajstiških znakov>`.
- Shema najemnika nastane, ko storitev prebere `TenantCreated`: v eni transakciji ustvari shemo, tabele in vrstico v
  registru. Ponovljen dogodek ne naredi ničesar.
- Vsaka transakcija teče v shemi najemnika iz žetona ali iz dogodka. Samo ena pot v kodi izbere shemo, in ta je
  testirana.
- Poizvedba, ki pozabi filtrirati po najemniku, zato ne more prebrati vrstic drugega najemnika: teh tabel v njeni
  shemi ni.
- Migracije tečejo za `shared` in nato za vsako shemo najemnika, zato se sheme ne razidejo.

**Nivo Kubernetes.** Model skupnih namestitev: vse organizacije uporabljajo iste pode. Imenski prostori ločijo
okolje in vrsto komponent (`prod`, `gateway`, `monitoring`), NetworkPolicy pa dovoli le potrebne povezave (prehod do
storitev, storitve do svoje baze, posrednika in identitete, payments, markets in market-maker do notranjih vrat
trading).

## Analiza

Za vsak nivo smo primerjali tri modele:

| Nivo | Skupno (pool) | Most (bridge) | Ločeno (silo) |
|---|---|---|---|
| Baza | skupne tabele s stolpcem `tenant_id` in politiko vrstic | **shema na najemnika** | baza na najemnika |
| Kubernetes | **skupne namestitve** | ena organizacija v svojem imenskem prostoru | vse storitve na najemnika |

- **Shema na najemnika** je močnejša od skupnih tabel: pozabljen filter ne seže do tujih podatkov, eno organizacijo
  pa lahko izvozimo ali izbrišemo z eno shemo. Cena: vsaka migracija teče enkrat na shemo, nov najemnik pa pomeni
  nove sheme v več bazah. Baza na najemnika bi bila za naš proračun predraga (sedem baz za vsako organizacijo).
- **Skupne namestitve** so na majhni gruči edina razumna izbira: imenski prostor na najemnika bi vsako organizacijo
  podražil za vse storitve. Ločitev je zato v storitvah in bazah, ne v podih. Če bi bilo treba, lahko eno organizacijo
  premaknemo v svoj imenski prostor (most), ker najemnik že potuje v vsakem dogodku in vsakem žetonu.
- **Najemnik samo iz žetona.** Najemnik iz poti ali telesa zahteve bi pomenil, da napadalec zamenja številko in dobi
  tuje podatke. Izjeme imajo vsaka svoj zanesljiv vir: sprejem vabila (najemnik iz kode vabila), webhook ponudnika
  (iz metapodatkov seje po preverjenem podpisu), klici med storitvami (iz zapisa klicatelja).

## Dokazi

- Testi dostopa: žeton organizacije A in vir organizacije B dasta `404`.
- Lokalni prikaz z dvema organizacijama (Acme in Globex Labs): vsaka vidi le svoje trge, kredite in člane.
- V bazi: sheme `tenant_...` z enakimi tabelami in ločenimi podatki.

## Omejitve in naslednji koraki

- ResourceQuota in LimitRange za imenski prostor `prod`.
- NetworkPolicy še ni preizkušena v gruči (zahteva omrežni vtičnik, ki politike uveljavlja).
- Filtriranje dnevnikov in metrik po najemniku v Grafani ([19](19-centralizirano-belezenje.md), [20](20-zbiranje-metrik.md)).
