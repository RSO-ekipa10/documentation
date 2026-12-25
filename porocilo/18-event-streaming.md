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
nosijo samo identifikatorje, nikoli imen ali e-poštnih naslovov.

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
  obnavlja, prebere tudi starejše dogodke. Strežnik ima 2 GiB diska, ki drži približno milijon dogodkov.
- **Objava: izhodna tabela.** Primer uporabe zapiše dogodek v tabelo `outbox` v isti transakciji kot spremembo.
  Prenosnik v storitvi tabelo objavlja po vrsti. Sprememba zato nikoli ne ostane brez dogodka in dogodek nikoli ne gre
  za spremembo, ki je bila preklicana. Pri več replikah objavlja le ena naenkrat (zaklep v PostgreSQL), da vrstni red
  ostane.
- **Brez dvojnikov ob objavi.** Id dogodka je glava `Nats-Msg-Id`; NATS v oknu dveh minut zavrže ponovljeno objavo.
- **Branje: trajni potrošniki.** Vsak bralec ima za vsak tok svojega trajnega potrošnika (pull consumer), ki si zapomni,
  do kod je prebral. Sporočilo bralec potrdi šele, ko je njegova sprememba v bazi potrjena skupaj z id dogodka v
  vhodni tabeli, zato ponovljena dostava ne spremeni ničesar.
- **Brez gesla, samo v gruči.** Posrednik je dosegljiv samo znotraj gruče; kdo se sme povezati, določa NetworkPolicy, ki
  jo v AKS uveljavlja Cilium.
  Na vrata 4222 smejo le storitve s seznama, na nadzorna vrata 8222 le imenski prostor `kube-system` (tam teče KEDA, ko je
  vklopljena), na vrata metrik 7777 pa le Prometheus.
- **Zaostanek potrošnikov.** Ob strežniku teče v istem podu izvoznik metrik NATS, ki za vsak tok in trajnega
  potrošnika pove, koliko sporočil še čaka, koliko jih ni potrjenih in koliko je bilo dostavljenih znova
  ([20](20-zbiranje-metrik.md)). Okvarjen izvoznik posrednika ne odklopi od storitev.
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
- Meritev porabe pomnilnika in diska v README repozitorija broker.
- Metrike zaostanka so prebrane iz lokalnega zagona z namenoma zaostalim potrošnikom; skripto preizkusa po
  namestitvi smo pognali v Dockerju.
- V AKS posrednik teče od 25. 12. 2026 in je ob
  [prvi namestitvi](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735) prestal preizkus z začasnim tokom.

## Omejitve in naslednji koraki

- Metrik zaostanka v AKS še nihče ne zbira, ker observability tam še ni nameščen ([20](20-zbiranje-metrik.md)).
- En strežnik NATS: ob ponovnem zagonu so dogodki nekaj sekund nedostopni (počakajo v izhodnih tabelah). Gruča treh
  strežnikov bi to odpravila, a potrebuje tri vozlišča.
