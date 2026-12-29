# 18. Event streaming

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ✓ narejeno |

## Zahteva

Implementirajte sporočilni sistem za komunikacijo med storitvami.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Sporočilni posrednik za asinhrono komunikacijo | ✓ | NATS JetStream, repozitorij [broker](https://github.com/RSO-ekipa10/broker) |
| Vsaj dve mikrostoritvi komunicirata prek njega | ✓ | vse storitve razen payment-provider; tabela spodaj |

## Kaj smo naredili

Vsaka storitev, ki objavlja, ima svoj tok (stream) v NATS JetStream. Dogodki so v obliki CloudEvents 1.0 (JSON) in
ljudi poznajo samo po identifikatorjih, nikoli po imenu ali e-poštnem naslovu. Tri besedila napišejo uporabniki: ime
organizacije, vprašanje trga in razlog za ustavitev.

| Tok | Objavi | Berejo |
|---|---|---|
| `TENANTS` | tenants: `TenantCreated`, `MemberJoined`, `MemberRoleChanged`, `TenantSuspended`, `TenantReactivated` | markets, trading, payments, market-data, audit |
| `PAYMENTS` | payments: `DepositSucceeded`, `DepositFailed`, `WithdrawalSucceeded`, `WithdrawalFailed` | trading, audit |
| `MARKETS` | markets: `MarketOpened`, `MarketClosed`, `MarketResolved`, `ShareLinkCreated`, `ShareLinkRevoked` | trading, market-maker, market-data, audit |
| `TRADING` | trading: `TradeExecuted`, `MarketFunded`, `MarketSettled`, `WithdrawalRefunded` | market-maker, market-data, payments, audit |

## Kako deluje

- **Subjekti.** `chance.<storitev>.<Dogodek>.<id najemnika>`, na primer
  `chance.payments.DepositSucceeded.<id>`. Bralec si izbere natanko dogodke, ki jih potrebuje, s filtrom.
- **Hramba.** Tok hrani dogodke 30 dni (po omejitvah, ne do potrditve), zato storitev, ki pride kasneje ali se
  obnavlja, prebere tudi starejše dogodke. Strežnik ima 2 GiB diska, od tega 1 GiB za tokove.
- **Poln tok ustavi samo svojo storitev.** Vsak tok ima rezerviran svoj prostor: `TENANTS` 128 MiB, `PAYMENTS` in `MARKETS` po
  192 MiB, `TRADING` 384 MiB. Poln tok novih dogodkov ne sprejme, starih pa ne briše, ker jih morda kdo še ni prebral. Novi počakajo
  v izhodni tabeli te storitve, objave drugih pa tečejo naprej.
- **Tok ali potrošnik, ki izgine.** Če se posrednik vrne brez podatkov, storitve markets, trading, market-data in market-maker
  brez ponovnega zagona spet naredijo svoje tokove in potrošnike. Nov potrošnik bere od začetka toka (market-maker samo nove
  dogodke), že obdelane pa zavrže vhodna tabela.
- **Objava: izhodna tabela.** Primer uporabe zapiše dogodek v tabelo `outbox` v isti transakciji kot spremembo.
  Prenosnik v storitvi tabelo objavlja po vrsti. Sprememba zato nikoli ne ostane brez dogodka in dogodek nikoli ne gre
  za spremembo, ki je bila preklicana. Pri več replikah objavlja le ena naenkrat (zaklep v PostgreSQL), da vrstni red
  ostane.
- **Brez dvojnikov ob objavi.** Id dogodka je glava `Nats-Msg-Id`; NATS v oknu dveh minut zavrže ponovljeno objavo.
- **Branje: trajni potrošniki.** Vsak bralec ima za vsak tok svojega trajnega potrošnika (pull consumer), ki si zapomni,
  do kod je prebral. Sporočilo bralec potrdi šele, ko je njegova sprememba v bazi potrjena skupaj z id dogodka v
  vhodni tabeli, zato ponovljena dostava ne spremeni ničesar.
  market-maker vhodne tabele nima (nima baze), spodaj.
- **Dve repliki, en potrošnik.** Oba poda storitve markets ali trading bereta z istim trajnim potrošnikom, zato vsak
  dogodek dobi samo eden; ponovitev, ki pride do drugega, zavrže vhodna tabela
  ([13](13-izolacija-in-toleranca-napak.md)).
- **market-data.** Trajni potrošnik `market-data` na tokovih `TENANTS`, `MARKETS` in `TRADING` bere od najstarejšega
  sporočila, ki ga tok še hrani. Neuspelo sporočilo dobi znova čez 5 sekund, ob dvajsetem neuspehu, če zanj ni kriva
  nedosegljiva baza, pa ga shrani v `shared.parked_events` in potrdi, da ne zadržuje drugih. Parkirana sporočila pokaže
  in ponovi `npm run parked` (`--retry`). Vrstni red med objavitelji ni pomemben: če dogodek trga pride pred
  `TenantCreated`, storitev shemo naredi takrat.
- **market-maker se odziva na dogodke.** Ob `MarketOpened` in ob vsakem `TradeExecuted` (nakup ali prodaja) znova
  prebere knjigo trga in zamenja ponudbe; `MarketClosed` in `MarketResolved` samo zapiše v dnevnik. Potrdi po
  obdelavi; po petem neuspehu zapiše napako in potrdi. Nov potrošnik dobi le nove dogodke, obstoječi pa preskoči
  dogodke, zapisane več kot 60 sekund pred zagonom. Izgubljen dogodek popravi pregled vseh odprtih trgov ob zagonu
  in nato vsakih 30 sekund.
- **Prodaja je posel.** `TradeExecuted` z `kind: sale` opiše prodajo kot nakup druge strani, zato ga bralci berejo kot
  vsak drug posel.
- **Brez gesla, samo v gruči.** Posrednik je dosegljiv samo znotraj gruče; kdo se sme povezati, določa NetworkPolicy, ki
  jo v AKS uveljavlja Cilium.
  Na vrata 4222 smejo le storitve s seznama, na nadzorna vrata 8222 le imenski prostor `kube-system` (tam teče KEDA, ko je
  vklopljena), na vrata metrik 7777 pa le Prometheus.
- **Zaostanek potrošnikov.** Ob strežniku teče v istem podu izvoznik metrik NATS, ki za vsak tok in trajnega
  potrošnika pove, koliko sporočil še čaka, koliko jih ni potrjenih in koliko je bilo dostavljenih znova
  ([20](20-zbiranje-metrik.md)). Okvarjen izvoznik posrednika ne odklopi od storitev.
- **Skaliranje po zaostanku.** Ko na storitev audit čaka več kot 50 dogodkov na pod, KEDA zažene drugi pod, pet minut po tem, ko
  zaostanka ni več, pa ga ustavi. Zaostanek prebere na nadzornih vratih posrednika. Procesor kot merilo ne bi zadoščal: pod je
  lahko miren, dogodki pa čakajo, na primer ob počasni bazi. Vsak dogodek se zapiše enkrat in veriga ostane cela, ne glede na to,
  kateri pod ga dobi.
- **Preizkus po namestitvi.** Argo CD po uskladitvi (PostSync) naredi začasen tok, vanj objavi sporočilo in ga prebere
  s trajnim potrošnikom. Če to spodleti, se vrne prejšnja različica ([6](06-cevovod-ci-cd.md)). Posrednik se izdaja
  prek repozitorija `deployments`.

## Analiza: zakaj NATS JetStream in ne Kafka

| | NATS JetStream | Kafka |
|---|---|---|
| Pomnilnik | izmerjeno 5-9 MiB v mirovanju, 42-48 MiB z 80 000 shranjenimi sporočili | okrog 1 GiB samo za JVM |
| Kanali | subjekti so brezplačni, lahko jih je na tisoče (po dogodku in najemniku) | teme in particije je treba načrtovati vnaprej |
| Kar potrebujemo | razpošiljanje več bralcem, vrstni red na objavitelja, odstranjevanje dvojnikov, ponovno branje | vse to, poleg tega particije za zelo velik promet in povezovalniki (Kafka Connect) |
| Upravljanje | en proces, en chart | posredniki in KRaft ali ZooKeeper |

Prijava projekta je predvidevala Kafko. Odločilna je bila velikost: Kafka bi na eni majhni gruči zasedla toliko
pomnilnika kot vse naše storitve skupaj, njenih prednosti (particije za zelo velik promet, ekosistem povezovalnikov)
pa ne potrebujemo. Cena NATS: manjši ekosistem in brez particij, zato vrstni red velja na objavitelja in subjekt, ne
na particijo.

- **Tok na objavitelja** namesto enega skupnega: vsak objavitelj sam ustvari in nastavi svoj tok, napaka v enem pa ne
  vpliva na druge.
- **Potrošniki pull** namesto push: bralec si vzame toliko sporočil, kot jih zmore, pritisk ostane na posredniku.

## Dokazi

- Integracijski testi objave in branja na pravem NATS (redostava, okvara bralca, ponovno branje).
- market-data in market-maker: `tests/integration/nats.integration.test.ts` (med drugim parkiranje in dve repliki na
  enem potrošniku v market-data).
- Meritev porabe pomnilnika in diska v README repozitorija broker.
- **Skaliranje v AKS**, 26. 12. 2026. Program je tri minute delal deljene povezave in jih preklical, povprečno 57 dogodkov na sekundo. En
  pod storitve audit brez omejitve dohaja 80 dogodkov na sekundo, zato smo mu za prikaz dovolili le 75 tisočink procesorja
  ([deployments #12](https://github.com/RSO-ekipa10/deployments/pull/12)):

  | Ura | Dogodek |
  |---|---|
  | 15.01.23 | dogodki začnejo prihajati |
  | 15.02.45 | dnevnik zaostaja 16 s |
  | 15.02.53 | KEDA prebere zaostanek, 868 dogodkov, in v isti sekundi zažene drugi pod |
  | 15.03.04 | drugi pod bere |
  | 15.03.41 | dnevnik zaostaja manj kot sekundo, dogodki še prihajajo |
  | 15.04.23 | konec obremenitve |
  | 15.08.22 | drugi pod se ustavi |

  Do 15.02.53 KEDA še ni imela številk: v AKS tečeta dva njena operaterja, odgovarja pa samo vodilni, in njen strežnik metrik ga
  je po vklopu našel šele po treh minutah.
- Metrike zaostanka so prebrane iz lokalnega zagona z namenoma zaostalim potrošnikom; skripto preizkusa po
  namestitvi smo pognali v Dockerju.
- V AKS posrednik teče od 25. 12. 2026 in je ob
  [prvi namestitvi](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735) prestal preizkus z začasnim tokom.
- **Zaostanek med obremenitvenim testom**, AKS, 27. 12. 2026 ([20](20-zbiranje-metrik.md#dokazi)): med 16.40 in 17.00 smo
  zaostanek vseh 15 potrošnikov v Prometheusu pogledali 41-krat in vsakič je bil 0.

## Omejitve in naslednji koraki

- KEDA je vklopljena samo za prikaz: njeni podi rezervirajo petino procesorja enega vozlišča, za naš promet pa en pod zadošča.
- Storitve se pri posredniku ne prijavijo vsaka zase. NetworkPolicy do njega spusti samo naše pode, vsak od njih pa bi lahko
  pisal v vse tokove. Naslednji korak je prijava za vsako storitev s pravico samo do njenih subjektov.
- En strežnik NATS: ob ponovnem zagonu so dogodki nekaj sekund nedostopni (počakajo v izhodnih tabelah). Gruča treh
  strežnikov bi to odpravila, a potrebuje tri vozlišča.
