# 8. Namestitev v oblak

| Obvezna | Točke | Stanje |
|---|---|---|
| da | 6 | ○ gruča in prijava sta pripravljeni, aplikacija v oblaku še ni tekla |

## Zahteva

Namestite aplikacijo v oblačnem okolju.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Oblačna platforma | ◐ | Microsoft Azure: gruča AKS `rso-cluster` obstaja in je ustavljena, identiteta za prijavo je narejena; aplikacija še ni nameščena |
| Javno dostopna gruča in aplikacija | ○ | prek API prehoda s certifikatom Let's Encrypt, po prvem vklopu in takrat, ko je gruča vklopljena |

## Kaj smo naredili

Gruča AKS teče samo, ko jo potrebujemo. Vklopi in izklopi jo workflow
[`cluster`](https://github.com/RSO-ekipa10/deployments/blob/main/.github/workflows/cluster.yml) v repozitoriju
[deployments](https://github.com/RSO-ekipa10/deployments): pred vsakim izklopom naredi varnostno kopijo baz, vsako noč
pa jo izklopi sam. Kaj teče v gruči, je zapisano v istem repozitoriju; po vklopu Argo CD od tam prinese najnovejše
različice ([6. Cevovod CI/CD](06-cevovod-ci-cd.md)).

Prijava v Azure je narejena in deluje. Različice devetih storitev in delov platforme se izdajajo v `deployments` in čakajo na prvi vklop.
Aplikacija v Azure še ni tekla in workflow `cluster` prave gruče še ni vklopil; izdane dele smo preizkusili v lokalnem
Kubernetesu.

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
  za cert-manager; `monitoring` za opazovanje; `argocd` za Argo CD. Njegova stran ni javna.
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
| vozlišče gruče (Standard_DS2_v2) | vsako uro, ko teče | okoli 0,14 USD na uro |
| javni naslov gruče | vedno | okoli 3,4 EUR na mesec |
| diski s podatki | vedno, po prvi namestitvi | okoli 2 USD na mesec |
| javni naslov aplikacije (Traefik) | vedno, po prvi namestitvi | izmerimo po prvi namestitvi |

Strošek ustavljene gruče smo izmerili: decembra 2026 je do 23. v mesecu nastalo 2,42 EUR, napoved za cel mesec je 3,39
EUR, vse za en javni naslov. Vozlišča, njihovi diski in nadzorna ravnina (control plane) ustavljene gruče v obračunu
niso. Druge vrednosti so po ceniku.

Največ stane vozlišče. Če bi teklo ves mesec (730 ur), bi samo zanj plačali približno 102 USD in v enem mesecu
porabili ves študentski kredit (okoli 100 USD); pri 40 urah uporabe na mesec stane manj kot 6 USD.

## Analiza

- **Azure AKS** priporoča predmet; upravljana nadzorna ravnina pomeni, da vzdržujemo le vozlišča.
- **Ustavimo celo gručo, ne posameznih storitev.** Ustavljene storitve ne prihranijo skoraj nič, ker plačujemo vozlišče.
  Cena: aplikacija je dosegljiva samo, ko je gruča vklopljena, na vklop je treba počakati, po izklopu pa Azure do
  naslednjega vklopa zahteva 15 do 30 minut.
- **Izklop je samodejen, vklop ročen.** Pozabljena gruča bi tekla vso noč in porabila kredit; pozabljen vklop ne stane
  nič.
- **Baza ostane v gruči.** Upravljan PostgreSQL bi tekel ves čas in bi po ceniku stal okoli 19 USD na mesec, za bazo,
  ki je nihče ne vpraša, ko so storitve ugasnjene. Najmanjši dovoli tudi manj povezav, kot jih imajo naše vloge skupaj
  ([3](03-podatkovna-baza-za-vsako-mikrostoritev.md)). Cena: za varnostne kopije skrbimo sami.
- **Ustavitev namesto brisanja gruče.** Izbrisana gruča bi bila še cenejša, a bi morali diske, skrivnosti in certifikat
  hraniti zunaj nje. Dokler ustavljena stane nekaj evrov na mesec, se to ne splača.
- **Majhna gruča.** Velikost vozlišč omejuje študentski kredit, zato smo izbrali lahke komponente: en strežnik
  PostgreSQL namesto sedmih, NATS namesto Kafke, Loki namesto Elasticsearch. Vsak zabojnik ima zahtevo za CPU in
  pomnilnik ter omejitev pomnilnika, zato Kubernetes ve, koliko podov gre na vozlišče.
- **Ena gruča in eno okolje.** Ločena gruča za testiranje bi podvojila stroške; razvoj in testi tečejo lokalno in v
  cevovodu.

## Dokazi

- **Prijava v Azure.** [Zagon `rollout`](https://github.com/RSO-ekipa10/deployments/actions/runs/51325714912) z dne
  23. 12. 2026 se je z OIDC prijavil v Azure in prebral stanje gruče (`Stopped`).
- **Izdane različice:** [`apps/versions`](https://github.com/RSO-ekipa10/deployments/tree/main/apps/versions).
- **Lokalni Kubernetes:** prva namestitev, nova in neuspela različica ter zagon vsega hkrati, tabela v
  [6. Cevovod CI/CD](06-cevovod-ci-cd.md#dokazi).
- Ob prvi namestitvi: javni naslov, posnetki zaslona aplikacije v oblaku in izpis `kubectl get pods -A`.

## Naslednji koraki

1. Gručo zmanjšati na eno vozlišče in samodejno skaliranje nastaviti na eno do dve (zdaj je nastavljeno na dve do
   pet), nato vklopiti uveljavljanje NetworkPolicy ([10](10-vecnajemnistvo.md)).
2. Prvi vklop z workflowom `cluster`. Do zdaj sta vklop in izklop preizkušena samo proti nadomestku za Azure.
3. Izdati še markets, trading, market-data, market-maker in observability.
4. Preveriti vse, kar lokalno ni dokazljivo: javno ime, certifikat Let's Encrypt, diske in to, da so podatki po
   izklopu in ponovnem vklopu še tam.
5. Izmeriti čas od vklopa do delujoče aplikacije, porabo pomnilnika na vozlišču in stroške ustavljene gruče s podatki.
