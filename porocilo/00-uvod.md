# Chance: pregled sistema

## Kaj je Chance

Organizacija bi rada vedela, kaj njeni člani zares pričakujejo, na primer ali bo projekt končan do marca. Anketa je
za to slabo merilo, ker odgovor nič ne stane. Napovedni trg vprašanje spremeni v trgovanje: člani kupujejo delnice
DA ali NE po ceni med 0,01 in 0,99 kredita, ob razrešitvi pa vsaka zmagovalna delnica izplača 1 kredit, poražena nič.
Cena zato pove, kako verjeten se izid zdi skupini.

Chance je oblačna platforma za več najemnikov. Vsaka organizacija (najemnik) ima svoje trge, člane, kredite in
skrbnike, ločene od drugih organizacij. Krediti nimajo realne vrednosti: člani jih polnijo in dvigujejo prek
simuliranega plačilnega ponudnika (1 kredit = 1 evrski cent).

## Vloge

| Vloga | Kdo | Kaj sme |
|---|---|---|
| skrbnik platforme (`platform-admin`) | upravljavec Chance | pregleda vse organizacije, jih začasno ustavi in znova aktivira |
| skrbnik organizacije (`tenant-admin`) | ustanovitelj organizacije in kdor mu to vlogo da | vabi člane, menja vloge, ustvari trg, ga financira s svojimi krediti, zapre in razreši |
| trgovec (`trader`) | član organizacije | polni in dviguje kredite, kupuje delnice DA ali NE in jih prodaja nazaj |

En uporabnik je lahko član več organizacij, v vsaki z drugo vlogo. Prijava vedno velja za eno organizacijo; med
organizacijami uporabnik preklopi s ponovno prijavo.

## Življenje trga

1. Skrbnik organizacije napiše osnutek trga: vprašanje, čas zaprtja, začetno ceno DA in znesek financiranja.
2. Ob odprtju trading z njegovega računa vzame financiranje in ga da botu tega trga (saga v storitvi markets).
3. Bot (market-maker) v knjigo naročil postavi do pet ponudb DA in pet ponudb NE. Trading pare delnic naredi iz botovih
   kreditov, ko jih nakup potrebuje.
4. Trgovci kupujejo s tržnimi naročili: nakup vzame najcenejše ponudbe ene strani. Dokler je trg odprt, lahko delnice
   tudi prodajo nazaj.
5. Ob času zaprtja markets trg zapre sam, skrbnik ga lahko zapre tudi prej. Skrbnik ga nato razreši z DA ali NE, ali z
   INVALID, če na vprašanje ni mogoče odgovoriti. Trading v isti transakciji izplača zmagovalne delnice, pri INVALID pa
   trgovcem vrne vplačano; ustvarjalec trga dobi, kar ostane.

Celoten potek trga, pologa in dviga med storitvami je narisan v [prilogi A](priloga-a-podatki-in-tokovi.md).

## Sistem od zunaj

```mermaid
flowchart LR
  trader(["Trgovec"]) --> chance
  admin(["Skrbnik organizacije"]) --> chance
  operator(["Skrbnik platforme"]) --> chance
  chance["<b>Chance</b><br/>napovedni trgi organizacij"]
  chance -->|"plačila, izplačila; webhook nazaj"| provider["Plačilni ponudnik<br/>(simuliran)"]
  chance -->|"tečaji valut"| rates["ExchangeRate-API"]
  chance -->|"prijava z računom Google"| google["Google"]
  chance -->|"potrditev naslova, novo geslo"| mail["Poštni strežnik"]
  github["GitHub in Docker Hub"] -->|"različice in slike"| chance
```

Vse, kar je znotraj polja Chance, je naše. Teče v eni gruči Kubernetes, le izvoz revizijske sledi je funkcija zunaj nje, na
Azure Functions ([16](16-serverless-funkcija.md)). Naslednji diagram polje odpre.

## Arhitektura

```mermaid
flowchart LR
  user["Brskalnik"] -->|HTTPS| gw["API prehod<br/>Traefik + oauth2-proxy"]
  gw --> web["web<br/>React"]
  gw --> identity["identity<br/>Keycloak"]
  gw --> tenants
  gw --> payments
  gw --> markets
  gw --> trading
  gw --> marketdata["market-data"]
  gw --> audit
  gw --> provider["payment-provider<br/>zunanji API"]

  payments -->|"HTTP: plačila, izplačila"| provider
  payments -->|"HTTPS: menjalni tečaji"| rates["ExchangeRate-API<br/>zunanji API"]
  provider -.->|"podpisani webhook"| gw
  payments -->|"gRPC: bremenitev"| trading
  markets -->|"HTTP: financiranje"| trading
  maker["market-maker"] -->|"HTTP: ponudbe bota"| trading
  tenants -->|"Admin API"| identity
  tenants -->|"HTTP: povezava za deljenje"| markets
  user -->|"HTTPS: izvoz"| export["audit-export<br/>Azure Functions"]
  export -->|"žeton uporabnika"| gw

  tenants -.-> nats[("NATS JetStream")]
  payments <-.-> nats
  markets <-.-> nats
  trading <-.-> nats
  nats -.-> audit
  nats -.-> marketdata
  nats -.-> maker

  tenants --- db[("PostgreSQL<br/>baza na storitev")]
  payments --- db
  markets --- db
  trading --- db
  marketdata --- db
  audit --- db
  identity --- db
```

Polne črte so sinhroni klici (HTTP, bremenitev gRPC), črtkane dogodki prek posrednika sporočil (puščica kaže od
objavitelja k bralcu).

- **Ena javna vstopna točka.** Vse zahteve, tudi spletna aplikacija in webhooki plačilnega ponudnika, gredo skozi
  API prehod. Prehod zaključi TLS, preveri žeton in grobo vlogo, omeji število zahtev in usmeri zahtevo po predponi
  poti ([23. API Gateway](23-api-gateway.md)).
- **Identiteta.** Keycloak izda žetone OIDC. Žeton nosi uporabnika, eno organizacijo in vlogo v njej; storitve
  najemnika vedno vzamejo iz žetona ([24. IAM, OAuth2, OIDC](24-iam-oauth2-oidc.md)).
- **Dogodki.** Vsaka storitev, ki objavlja, ima svoj tok v NATS JetStream (`TENANTS`, `PAYMENTS`, `MARKETS`,
  `TRADING`). Dogodek se zapiše v izhodno tabelo v isti transakciji kot sprememba in se objavi pozneje
  ([18. Event streaming](18-event-streaming.md)).
- **Podatki.** En strežnik PostgreSQL z ločeno bazo in ločeno prijavno vlogo za vsako storitev. Znotraj baze ima vsak
  najemnik svojo shemo, le v bazi storitve tenants ga loči varnost na nivoju vrstic ([3. Podatkovna baza](03-podatkovna-baza-za-vsako-mikrostoritev.md),
  [10. Večnajemništvo](10-vecnajemnistvo.md)).
- **Denar na enem mestu.** Vsi krediti in delnice so v storitvi trading, v knjigi dogodkov, ki se ne spreminja, samo
  dopolnjuje. Druge storitve kredite zahtevajo s klicem in jih nikoli ne hranijo same
  ([12. Event sourcing in CQRS](12-event-sourcing-in-cqrs.md)).
- **Pot v gručo.** Cevovod storitve zgradi sliko in novo različico zapiše v repozitorij `deployments`, Argo CD v gruči
  jo prevzame ([6. Cevovod CI/CD](06-cevovod-ci-cd.md)). Gruča teče samo, ko jo potrebujemo; aplikacija je v njej prvič
  tekla 25. 12. 2026. market-data in observability sta se pridružila dan pozneje
  ([8. Namestitev v oblak](08-namestitev-v-oblak.md)).

## Cilji kakovosti

»Hitro« in »zanesljivo« se ne da preveriti, zato je vsak cilj zapisan kot dogodek z mejo. Zadnji stolpec je izmerjen v AKS
26. 12. 2026.

| Kaj se zgodi | V kakšnih razmerah | Kaj mora sistem narediti | Meja | Izmerjeno |
|---|---|---|---|---|
| pod baze izgine | obiskovalec vsake pol sekunde nekaj zahteva | vse storitve se povežejo same, brez posega | 60 s | 14 s ([13](13-izolacija-in-toleranca-napak.md#dokazi)) |
| izide nova različica spletne strani | brskalniki stran ves čas odpirajo | stran se odpre v stari ali novi različici | 99 % odpiranj | 99,8 %, 998 od 1000 ([13](13-izolacija-in-toleranca-napak.md#dokazi)) |
| dogodkov je več, kot jih en pod zapiše | 57 dogodkov na sekundo, podu omejen procesor | drugi pod se zažene sam in dnevnik dohiti (KEDA, vklopljena za ta prikaz) | 1 min po zagonu poda | 48 s ([18](18-event-streaming.md#dokazi)) |
| pologe je treba ustaviti | aplikacija je v uporabi | pologi stojijo, dvigi tečejo, nič se ne zažene znova | 2 min po združitvi | 53 s ([14](14-upravljanje-s-konfiguracijo.md)) |
| razvijalec združi spremembo storitve | gruča teče | sprememba je preizkušena in v gruči | 10 min | mediana 3,2 min, največ 4,4 min ([6](06-cevovod-ci-cd.md#dokazi)) |
| član ene organizacije zahteva vir druge | veljaven žeton, znan id | vir zanj ne obstaja | vedno `404` | `404` pri trgu, ponudbi in članih, dnevnik samo svoj ([8](08-namestitev-v-oblak.md#dokazi)) |
| trg se razreši | nakupi na obeh straneh, financiranje skrbnika | krediti ne nastanejo in ne izginejo | razlika 0 | 0 ([8](08-namestitev-v-oblak.md#dokazi)) |

Meje so naše in veljajo za aplikacijo te velikosti; sistem z resničnim denarjem bi imel strožje.

## Mikrostoritve

| Storitev | Odgovornost | Podatki | Avtor |
|---|---|---|---|
| [tenants](https://github.com/RSO-ekipa10/tenants) | organizacije, vabila, članstva in vloge; Keycloak uskladi s članstvi | baza `tenants` | Erik |
| [payments](https://github.com/RSO-ekipa10/payments) | pologi in dvigi prek plačilnega ponudnika, saga dviga s povračilom | baza `payments` | Erik |
| [audit](https://github.com/RSO-ekipa10/audit) | revizijska sled vseh poslovnih dogodkov z verigo zgoščevalnih vrednosti | baza `audit` | Erik |
| [markets](https://github.com/RSO-ekipa10/markets) | trgi in njihovo življenje: osnutek, odpiranje, odprt, zaprt, razrešen | baza `markets` | Dominik |
| [trading](https://github.com/RSO-ekipa10/trading) | knjiga kreditov in delnic, nakupi in prodaje, poravnava trgov | baza `trading` | Dominik |
| [market-data](https://github.com/RSO-ekipa10/market-data) | bralni model: seznami trgov s cenami in zgodovina cen, prek REST in GraphQL | baza `market_data` | Dominik |
| [market-maker](https://github.com/RSO-ekipa10/market-maker) | bot, ki na vsakem odprtem trgu drži ponudbe DA in NE | brez baze | Dominik |

## Ostali repozitoriji

| Repozitorij | Vloga |
|---|---|
| [web](https://github.com/RSO-ekipa10/web) | spletna aplikacija (React, Vite, TypeScript) |
| [payment-provider](https://github.com/RSO-ekipa10/payment-provider) | simulirani zunanji plačilni ponudnik z lastnim API-jem |
| [identity](https://github.com/RSO-ekipa10/identity) | Keycloak z realmom `chance` |
| [gateway](https://github.com/RSO-ekipa10/gateway) | API prehod: Traefik, oauth2-proxy, cert-manager |
| [database](https://github.com/RSO-ekipa10/database) | strežnik PostgreSQL z bazo in vlogo za vsako storitev |
| [broker](https://github.com/RSO-ekipa10/broker) | posrednik sporočil NATS JetStream |
| [observability](https://github.com/RSO-ekipa10/observability) | Fluent Bit, Loki, Prometheus, Tempo in Grafana |
| [audit-export](https://github.com/RSO-ekipa10/audit-export) | brezstrežniška funkcija za izvoz revizijske sledi |
| [deployments](https://github.com/RSO-ekipa10/deployments) | kaj teče v gruči: različica vsake storitve, Argo CD, vklop in izklop gruče |
| [infrastructure](https://github.com/RSO-ekipa10/infrastructure) | Terraform za gručo, prijavo v Azure in nastavitve organizacije GitHub, omejitve imenskega prostora `prod` |
| [.github](https://github.com/RSO-ekipa10/.github) | skupni cevovod CI/CD, profil organizacije, predloge |
| documentation | ta dokumentacija |

## Tehnologije

| Področje | Izbira |
|---|---|
| Storitve | TypeScript na Node.js, Fastify, Vitest, ESLint |
| Spletni vmesnik | React, Vite, oidc-client-ts, streženo z nginx |
| Podatki | PostgreSQL 18 |
| Dogodki | NATS JetStream, dogodki v obliki CloudEvents 1.0 |
| Identiteta | Keycloak 26, OAuth2 in OpenID Connect |
| Vstopna točka | Traefik v3 prek Gateway API, oauth2-proxy, cert-manager z Let's Encrypt |
| Zabojniki in namestitev | Docker, Docker Hub, Helm, Kubernetes (Azure AKS) |
| Dostava | GitHub Actions s skupnim workflowom za vse storitve, Argo CD v gruči |
| Infrastruktura | Terraform (azurerm, github) |
| Opazovanje | Fluent Bit, Loki, Prometheus, OpenTelemetry s Tempo, Grafana |
