# 8. Namestitev v oblak

| Obvezna | Točke | Stanje |
|---|---|---|
| da | 6 | ✓ aplikacija v Azure teče od 25. 12. 2026, dosegljiva je takrat, ko je gruča vklopljena |

## Zahteva

Namestite aplikacijo v oblačnem okolju.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Oblačna platforma | ✓ | Microsoft Azure: gruča AKS `rso-cluster` |
| Javno dostopna gruča in aplikacija | ✓ | <https://chance-ekipa10.denmarkeast.cloudapp.azure.com>, prek API prehoda s certifikatom Let's Encrypt; naslov odgovarja samo, ko je gruča vklopljena |

## Kaj smo naredili

Gruča AKS teče samo, ko jo potrebujemo. Vklopi in izklopi jo workflow
[`cluster`](https://github.com/RSO-ekipa10/deployments/blob/main/.github/workflows/cluster.yml) v repozitoriju
[deployments](https://github.com/RSO-ekipa10/deployments): pred vsakim izklopom naredi varnostno kopijo baz, vsako noč
pa jo izklopi sam. Kaj teče v gruči, je zapisano v istem repozitoriju; po vklopu Argo CD od tam prinese najnovejše
različice ([6. Cevovod CI/CD](06-cevovod-ci-cd.md)).

25. 12. 2026 je `cluster` aplikacijo prvič namestil v Azure. V gruči so tekli tenants, payments, audit, markets, trading,
market-maker, spletna stran, plačilni ponudnik, prehod, Keycloak, baza in posrednik. Uro pozneje je isti workflow naredil
kopijo baz in gručo ustavil. market-data in observability takrat še nista bila izdana, zato v gruči ni bilo zgodovine cen,
Grafane in skupnih dnevnikov. Argo CD ju je namestil 26. 12. 2026 ([dokazi](#dokazi)).

## Kako deluje

```mermaid
flowchart LR
  subgraph vklop["Vklop: ročno"]
    direction TB
    start["zažene gručo"] --> secrets["nastavi skrivnosti"] --> argo["namesti ali posodobi Argo CD"]
    argo --> versions["Argo CD prinese<br/>najnovejše različice"] --> smoke["preizkus vsake storitve"]
  end
  subgraph izklop["Izklop: ročno ali vsako noč"]
    direction TB
    wait["počaka na konec<br/>posodobitve gruče"] --> backup["varnostna kopija baz"] --> stop["ustavi gručo"]
  end
  vklop -->|"aplikacija je dosegljiva"| izklop
  izklop -->|"diski in različice ostanejo"| vklop
```

- **Vklop** se konča zeleno šele, ko uspejo preizkusi vseh storitev. Različico, ki takrat spodleti, zamenja s prejšnjo.
- **Izklop.** Nočni izklop je ob 23.17 po zimskem času, z dvema ponovitvama, če GitHub kateri zagon izpusti. Za dneve,
  ko mora gruča teči tudi ponoči, spremenljivka `KEEP_RUNNING_UNTIL` določi datum. Neuspela kopija gruče ne zadrži,
  ker disk s podatki ostane, zagon pa se konča rdeče. Rdeč je tudi, če Azure ustavitve ne potrdi.
- **Vrstni red ni pomemben.** Storitve počakajo na bazo, posrednika in ponudnika identitet, zato se lahko po vklopu vse
  zažene hkrati ([13](13-izolacija-in-toleranca-napak.md)). Argo CD začne z imenskimi prostori in omejitvami imenskega
  prostora `prod`.
- **Imenski prostori.** `prod` za storitve, bazo in posrednik; `gateway` za Traefik in oauth2-proxy; `cert-manager`
  za cert-manager; `monitoring` za opazovanje; `argocd` za Argo CD. Njegova stran ni javna in do nje ne pride noben pod v
  gruči; odpremo jo s `kubectl port-forward`.
- **Brez privilegiranih podov.** Imenski prostori `prod`, `gateway` in `cert-manager` imajo oznako Pod Security `restricted`:
  Kubernetes v njih zavrne pod, ki bi tekel kot root, si pridobil dodatne pravice ali priklopil disk vozlišča. Izjema je
  `monitoring`, ker zbiralnik dnevnikov bere datoteke vozlišča.
- **Omrežna pravila.** Omrežje gruče je Cilium, ki uveljavlja NetworkPolicy. Vklopili smo ga pred prvo namestitvijo; prej
  je AKS pravila prezrl ([10](10-vecnajemnistvo.md)).
- **Eno ali dve vozlišči.** Samodejno skaliranje doda drugo vozlišče, ko kateri pod na prvem nima prostora, in ga odstrani,
  ko ni več potrebno.
- **Javni dostop.** Javni naslov ima samo Traefik (Service tipa LoadBalancer). Azure mu da stalno ime
  `chance-ekipa10.denmarkeast.cloudapp.azure.com`, ki ostane isto tudi, ko se naslov zamenja, zato lastne domene ne
  potrebujemo. cert-manager za to ime pridobi certifikat Let's Encrypt prek izziva HTTP-01, prehod pa preusmeri HTTP na
  HTTPS ([23. API Gateway](23-api-gateway.md)).
- **Kdo sme do gruče.** Prijavi se samo repozitorij `deployments`, brez shranjenega gesla. V Azure sme gručo
  prebrati, zagnati in ustaviti, ne pa je spremeniti ali izbrisati; znotraj gruče ima skrbniški dostop
  ([22. Terraform](22-terraform.md)).

## Stroški

| Kaj | Kdaj plačamo | Koliko |
|---|---|---|
| eno vozlišče (Standard_DS2_v2) | vsako uro, ko teče | okoli 0,14 USD na uro |
| cela gruča z dvema vozliščema | vsako uro, ko teče | okoli 0,35 USD na uro |
| javni naslov gruče | vedno | okoli 3,4 EUR na mesec |
| diski s podatki | vedno, od prve namestitve | okoli 2 USD na mesec |
| javni naslov aplikacije (Traefik) | vedno, od prve namestitve | še ni izmerjeno |

Strošek ustavljene gruče smo izmerili pred prvo namestitvijo: decembra 2026 je do 23. v mesecu nastalo 2,42 EUR, napoved
za cel mesec je bila 3,39 EUR, vse za en javni naslov. Vozlišča, njihovi diski in nadzorna ravnina (control plane)
ustavljene gruče v obračunu niso. Druge vrednosti so po ceniku.

Aplikacija zdaj potrebuje dve vozlišči. Če bi gruča tekla ves čas, bi študentski kredit (okoli 100 USD) porabila v
približno dvanajstih dneh; 40 ur uporabe na mesec stane okoli 14 USD.

## Analiza

- **Azure AKS** priporoča predmet; upravljana nadzorna ravnina pomeni, da vzdržujemo le vozlišča.
- **Ustavimo celo gručo, ne posameznih storitev.** Ustavljene storitve ne prihranijo skoraj nič, ker plačujemo vozlišče.
  Cena: aplikacija je dosegljiva samo, ko je gruča vklopljena, na vklop je treba počakati, po izklopu pa Azure do
  naslednjega vklopa zahteva 15 do 30 minut.
- **Izklop je samodejen, vklop ročen.** Pozabljena gruča bi tekla vso noč in porabila kredit; pozabljen vklop ne stane
  nič.
- **Proračun opozori, ne ustavi.** Od 29. 12. 2026 Azure pošlje e-pošto, ko mesec stane 20 in ko stane 40 (v valuti računa).
  Sporočilo zamuja dan ali dva, ker Azure strošek izve šele po 8 do 24 urah in ga primerja enkrat na dan. Posamezen dan
  zato še vedno varuje samodejni izklop ([22](22-terraform.md)).
- **Zmanjkalo je rezerviranega procesorja, ne pomnilnika.** Vsak zabojnik ima zahtevo za CPU in pomnilnik ter omejitev
  pomnilnika, zato Kubernetes ve, koliko podov gre na vozlišče. Ob prvi namestitvi so zahteve na enem vozlišču zasedle
  99 % procesorja in 58 % pomnilnika. Načrtovali smo eno vozlišče, drugo pa samo za konice. Zahteva je rezervacija, ne
  poraba: tenants, payments, audit in trading so v AKS porabili vsak manj kot 10 tisočink jedra, zato mikrostoritve zdaj
  rezervirajo po 25. Vozlišča to ni prihranilo, ker sta medtem prišla še market-data in nadzor. 27. 12. 2026 so vsi podi skupaj
  rezervirali 2,1 jedra, vozlišče pa jih ponudi 1,9. Dobro polovico (1,13) vzamejo sistemski podi AKS, `prod` 0,48, nadzor 0,26 in
  prehod 0,12.
- **Nadzor stane pomnilnik, ne procesorja.** Grafana, Prometheus, Loki, Tempo in Fluent Bit skupaj porabijo okoli 0,03 jedra in
  610 MiB, od tega Grafana 340 MiB. Tečejo v gruči; upravljane Grafane v Azure nimamo, zato ob ustavljeni gruči plačamo le tri
  majhne diske.
- **Lahke komponente.** Velikost vozlišč omejuje študentski kredit, zato en strežnik PostgreSQL namesto sedmih, NATS
  namesto Kafke in Loki namesto Elasticsearch.
- **Baza ostane v gruči.** Upravljan PostgreSQL bi tekel ves čas in bi po ceniku stal okoli 19 USD na mesec, za bazo,
  ki je nihče ne vpraša, ko so storitve ugasnjene. Najmanjši dovoli tudi manj povezav, kot jih imajo naše vloge skupaj
  ([3](03-podatkovna-baza-za-vsako-mikrostoritev.md)). Cena: za varnostne kopije skrbimo sami.
- **Ustavitev namesto brisanja gruče.** Izbrisana gruča bi bila še cenejša, a bi morali diske, skrivnosti in certifikat
  hraniti zunaj nje. Dokler ustavljena stane nekaj evrov na mesec, se to ne splača.
- **Ena gruča in eno okolje.** Ločena gruča za testiranje bi podvojila stroške; razvoj in testi tečejo lokalno in v
  cevovodu.

## Dokazi

**[Prva namestitev](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735)**, 25. 12. 2026, na gruči, ki je
že tekla z enim vozliščem in brez aplikacije. Zelena je bila po 6 minutah in 2 sekundah:

| Čas od začetka | Kaj je bilo narejeno |
|---|---|
| 0 min 51 s | skrivnosti nastavljene |
| 1 min 48 s | Argo CD nameščen |
| 3 min 1 s | prva dela (web in payment-provider) sta prestala preizkus |
| 4 min 54 s | pripravljeni baza, posrednik in večina storitev |
| 5 min 53 s | vseh 17 aplikacij Argo CD usklajenih in zdravih, zadnji Keycloak |

Drugo vozlišče je bilo pripravljeno po približno minuti in pol. Nekaj podov se je medtem znova zagnalo in opomoglo brez
ročnega posega ([11](11-preverjanje-zdravja.md)). Certifikat Let's Encrypt je prišel v prvem poskusu.

**Od zunaj**, prek javnega naslova:

| Zahteva | Odgovor |
|---|---|
| `http://...` | `301` na `https://...` |
| `/` | `200`, z glavama HSTS in Content-Security-Policy |
| `/realms/chance` (Keycloak) | `200` |
| `/v1/me`, `/v1/markets` brez žetona | `401` |
| `/admin`, `/realms/master`, `/v1/internal/...` | `403` |

**Pomnilnik v uporabi:** storitve Node.js 30 do 40 MiB vsaka, Keycloak 480 MiB, Argo CD skupaj okoli 370 MiB, PostgreSQL
140 MiB, spletni strežnik 3 MiB.

**[Izklop](https://github.com/RSO-ekipa10/deployments/actions/runs/51827889270)** uro pozneje: kopija vseh baz v 24 s, nato
ustavitev, ki jo je Azure potrdil po 1 minuti in 39 sekundah.

**[Vklop ustavljene gruče](https://github.com/RSO-ekipa10/deployments/actions/runs/51931161384)** z workflowom `cluster`,
26. 12. 2026. Od začetka do 17 zdravih aplikacij je minilo 9 minut in 22 sekund:

| Del | Trajanje |
|---|---|
| zagon gruče v Azure | 6 min 30 s |
| skrivnosti | 21 s |
| Argo CD | 1 min 13 s |
| baza, posrednik in vse storitve | 59 s |

Podatki so ustavitev preživeli: Keycloak je v bazi našel svoj realm in uvoz preskočil. Naslednji dan je
[vklop](https://github.com/RSO-ekipa10/deployments/actions/runs/52126627844), pri katerem je Argo CD prinesel tudi nove različice
sedmih delov, trajal 12 minut in 43 sekund.

**Celotna aplikacija v brskalniku**, 26. 12. 2026. Avtomatiziran brskalnik je na javnem naslovu odigral tri osebe: skrbnico
organizacije, trgovca in članico druge organizacije. En prehod ima okoli 40 preverjanj in traja eno minuto:

| Področje | Kaj je bilo preverjeno |
|---|---|
| račun | registracija s potrditvenim sporočilom (prišlo je v 6 do 10 s), prijava, pozabljeno geslo, odjava |
| organizacija | nova organizacija, vabilo s kodo, sprememba vloge; zadnji skrbnik se vlogi ne more odpovedati |
| denar | polog na strani ponudnika, zavrnjeno plačilo, dvig; zahteva, ponovljena z istim ključem, je en polog |
| trgovanje | nov trg, prva ponudba ustvarjalca trga po 6 s, nakup YES in NO, zavrnjen nakup brez kritja |
| konec trga | 1.000 kreditov financiranja in 80 kreditov nakupov: 97,17 izplačanih in 982,83 vrnjenih, brez razlike |
| trg, ki ga nihče ne zapre | zaprl se je sam; po izidu INVALID imajo vsi natanko toliko kot prej |
| meje | osem dejanj z napačno vlogo `403`, vir druge organizacije `404`, notranji naslovi zaprti, preveč zahtev `429` |
| revizijska sled | dogodki vseh teh dejanj so zapisani, z osebo, ki jih je naredila; veriga je cela |

![Nakup delnic v aplikaciji v oblaku](slike/nakup.png)

Prehod je našel tri napake, ki jih testi posameznih storitev niso mogli videti, ker nastanejo med deli:

- Strani za člane in vabila sta imeli naslov pod `/admin`, ki ga prehod zapira zaradi konzole Keycloaka. Iz menija sta se
  odprli, ob osvežitvi pa vrnili `Forbidden` ([web #20](https://github.com/RSO-ekipa10/web/pull/20)).
- Med posodobitvijo je stran lahko ostala prazna: dokument je prišel iz ene različice, njegova skripta pa je bila zahtevana
  od poda druge ([web #21](https://github.com/RSO-ekipa10/web/pull/21), [13](13-izolacija-in-toleranca-napak.md)).
- Revizijska sled je pri spremembi vloge za izvajalca zapisala člana namesto skrbnice
  ([audit #14](https://github.com/RSO-ekipa10/audit/pull/14)).

**Nova različica v delujoči gruči:** samodejna posodobitev storitve tenants, [6](06-cevovod-ci-cd.md#dokazi). Kaj je
izdano, kaže [`apps/versions`](https://github.com/RSO-ekipa10/deployments/tree/main/apps/versions).

**Zadnja dva dela**, 26. 12. 2026. Argo CD je namestil še market-data in observability. Oba sta zdrava in sta prestala
preizkus po namestitvi, ki pa pove le tole:

| Del | Kaj preizkus preveri |
|---|---|
| market-data | sonda pripravljenosti prek Service odgovori; sonda vpraša bazo |
| observability | Grafana odgovori in doseže svojo bazo, Prometheus, Loki in Tempo so pripravljeni, Prometheus uspešno zajema vsaj en cilj |

`/v1/market-data` brez žetona na javnem naslovu vrne `401`.

Kar preizkus ne pove, smo istega dne pregledali prek javnega naslova in v shrambah nadzora:

- **market-data.** Po prvem zagonu je v približno 70 sekundah prebral okoli 18.000 starejših dogodkov. Vseh 22 trgov preizkusne
  organizacije je imelo tam enako stanje kot v markets. Nov trg in nakup sta bila vidna v manj kot sekundi, cena in
  zgodovina sta bili prek REST in GraphQL enaki, druga organizacija pa je dobila `404`.
- **observability.** Metrike, dnevniki in sledi se zbirajo; izmerjene vrednosti so v poglavjih
  [19](19-centralizirano-belezenje.md#dokazi) in [20](20-zbiranje-metrik.md#dokazi).

**Obremenitev in izpadi**, 27. 12. 2026 med 16. in 18. uro. Test celotne aplikacije v brskalniku je pred temi preizkusi in po
njih prestal vseh 44 preverjanj:

| Preizkus | Izid | Več |
|---|---|---|
| deset hkratnih uporabnikov, 7 minut | 3.530 zahtev, nobena neuspešna, 95 % v 44 ms | [20](20-zbiranje-metrik.md) |
| 25 branj na sekundo iz market-data | drugi pod, ko je poraba presegla mejo; po koncu spet eden | [7](07-helm-charts.md) |
| izbrisan eden od dveh podov markets, nato trading | 118 poslov med tem, nobene napake; nov pod v 3 s | [13](13-izolacija-in-toleranca-napak.md) |
| izbrisan pod baze | 13 s `503`, nato vse samo spet deluje | [13](13-izolacija-in-toleranca-napak.md#dokazi) |
| obnova baze iz kopije poleg žive | 1,3 s, vse vrstice enake | [3](03-podatkovna-baza-za-vsako-mikrostoritev.md#dokazi) |
| ustavljena organizacija | spremembe zavrnjene, branje in dvig delujeta | [10](10-vecnajemnistvo.md#dokazi) |
| trg, razrešen z INVALID prek gumba | vsi imajo natanko toliko kreditov kot prej | [15](15-graficni-vmesnik.md) |
| prijava z Googlom | uspela | [24](24-iam-oauth2-oidc.md#dokazi) |

**Drugi krog**, 28. 12. 2026 med 9.45 in 10.45. Test celotne aplikacije je na začetku in na koncu prestal vseh 44 preverjanj.

| Preizkus | Izid | Več |
|---|---|---|
| menjalni tečaji iz zunanje storitve | denarnica pokaže tri valute; en klic za vse pode | [9](09-zunanji-api.md#dokazi) |
| ponovni zagon enega od dveh vozlišč | storitve z enim podom do 90 s nedosegljive, ostale z nekaj napakami; vse nazaj brez posega | [13](13-izolacija-in-toleranca-napak.md#dokazi) |
| ena organizacija obnovljena iz kopije, nato odstranjena | druge nedotaknjene | [10](10-vecnajemnistvo.md#dokazi) |
| nova skrivnost med delovanjem | znova se zaženeta samo storitvi, ki jo uporabljata | [14](14-upravljanje-s-konfiguracijo.md#dokazi) |
| raven dnevnika med delovanjem | spremenjena in vrnjena brez ponovnega zagona | [14](14-upravljanje-s-konfiguracijo.md#dokazi) |
| nova različica prehoda | 10.776 zahtev v 15 minutah, nobena neuspešna | [23](23-api-gateway.md#dokazi) |

Ta dan je v gruči vsak od dveh podov storitve markets tekel na svojem vozlišču, enako vsak od podov storitve trading.

## Ko kaj ne deluje

Iz napak, ki smo jih v gruči ali pred njo res imeli:

| Kaj vidimo | Vzrok | Kaj narediti |
|---|---|---|
| naslov aplikacije se ne odpre | gruča je ugasnjena; ugasne se sama štiri ure po vklopu in ponoči | workflow `cluster` z `on`, približno 10 minut |
| po vklopu se storitve znova zaganjajo | baza ali Keycloak še nista pripravljena | nič, v nekaj minutah se postavijo same; workflow `cluster` ob vklopu čaka nanje in izpiše, katera še ne odgovarja |
| `rollout` je rdeč | različica ni postala pripravljena, je padla na preizkusu ali pa z njo naslov aplikacije ne odgovarja | povzetek zagona pove vzrok in ali je prejšnja različica že nazaj; popravek pride kot nova različica |
| pod je pripravljen, dogodkov pa ne bere; v dnevniku `consumer already exists` | različica želi drugačne nastavitve porabnika, kot jih ima posrednik | `consumers.addOrUpdate` namesto `add`; zamujeni dogodki pridejo sami |
| `kubectl get hpa` kaže `<unknown>` | strežnik metrik KEDA po vklopu še ni našel vodilnega operaterja | počakati do pet minut |
| `503 identity_provider_unavailable` | storitev ne dobi ključev ali žetona od Keycloaka | preveriti pod `identity`; že izdani žetoni veljajo do svojega izteka, pet minut |
| `403` na naslovu, ki se iz menija odpre | prehod to pot zapira | pravila poti v repozitoriju gateway |
| `429` | preveč zahtev z enega naslova ali ene organizacije | počakati, kolikor pove `Retry-After` |
| `terraform plan` ne more prebrati gruče | ustavljena gruča ne izda poverilnic | gručo vklopiti ali, za druge vire, `-refresh=false` |

## Omejitve in naslednji koraki

1. **V AKS še ni preizkušeno:** izpad vozlišča, na katerem teče baza, in obnova celega strežnika. Znova zagnali smo le vozlišče brez
   baze ([13](13-izolacija-in-toleranca-napak.md#dokazi)). Oznake Pod Security in pravila za odhodne povezave smo dodali po zadnjem
   izklopu gruče, 28. 12. 2026. Z njimi je v lokalnem Kubernetesu (k3s) vseh 16 aplikacij postalo zdravih, v AKS pa še ne tečejo.
2. **GitHub nočni izklop zamuja.** 24. in 25. 12. 2026 je prvi od treh zagonov namesto ob 23.17 stekel okoli 3.40. Gruča, ki
   jo pozabimo ugasniti, bi zato tekla dobre štiri ure dlje, kar je približno 1,5 USD. 28. 12. 2026 je zadnji od treh zamudil še več: namesto ob
   3.17 je prišel ob 10.52 in po kopiji baz ugasnil gručo, ki smo jo zjutraj vklopili. Zdaj gručo, vklopljeno v zadnjih štirih
   urah, pusti pri miru; ta se ugasne sama štiri ure po vklopu.
3. Izmeriti je treba strošek ustavljene gruče, odkar so na njej podatki.
