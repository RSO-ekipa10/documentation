# Priloga A: podatki in poslovni tokovi

Kdo je lastnik katerih podatkov, kako pridejo kopije k drugim storitvam in kako potekajo polog, dvig in trg od začetka do
konca.

## Kdo ima katere podatke

Vsak podatek ima eno storitev, ki ga sme spremeniti. Druge imajo kvečjemu kopijo, ki jo osvežijo dogodki. V oklepajih so
imena tabel.

| Storitev | Podatki, ki jih spreminja samo ona | Kopije tujih podatkov | Kopijo osveži |
|---|---|---|---|
| tenants | organizacije (`tenants`), članstva in vloge (`memberships`), vabila z zgoščeno vrednostjo kode (`invite_codes`), čakalna vrsta za Keycloak (`identity_sync`) | nobenih | |
| identity (Keycloak) | uporabniki, gesla, seje, računi Google | organizacije in vloge članov, da pridejo v žeton | tenants prek Admin API |
| payments | pologi (`deposits`), dvigi (`withdrawals`), prejeti webhooki (`provider_events`) | seznam organizacij, menjalni tečaji (`exchange_rates`) | `TenantCreated`; ExchangeRate-API enkrat na dan |
| trading | knjiga dogodkov (`ledger_events`), stanja kreditov (`accounts`), delnice (`positions`), ponudbe bota (`bot_orders`) | trgi (`market_state`), organizacije in njihovo stanje | dogodki storitev markets in tenants |
| markets | trgi (`markets`), odpiranja v teku (`pending_openings`), povezave za deljenje (`share_links`) | organizacije, njihova imena in stanje | dogodki storitve tenants |
| market-data | nobenih, vse je izpeljano iz dogodkov | povzetki trgov (`market_summaries`), zgodovina cen (`price_points`) | dogodki storitev markets in trading |
| audit | dnevnik z verigo zgoščenih vrednosti (`audit_entries`) | seznam organizacij | vsi štirje tokovi |
| market-maker | nobenih, nima baze | | knjigo trga vsakič prebere iz trading |
| payment-provider | seje plačil in izplačila, samo v pomnilniku | | |

Krediti so torej samo v trading. payments ve, koliko je bilo vplačano in izplačano, stanja uporabnika pa ne hrani.

```mermaid
flowchart LR
  tenants["<b>tenants</b><br/>organizacije, članstva, vabila"]
  markets["<b>markets</b><br/>trgi, povezave za deljenje"]
  trading["<b>trading</b><br/>krediti, delnice, posli"]
  payments["<b>payments</b><br/>pologi, dvigi"]
  marketdata["<b>market-data</b><br/>cene, izpeljano"]
  maker["<b>market-maker</b><br/>brez podatkov"]

  tenants -.->|"TenantCreated<br/>TenantSuspended<br/>TenantReactivated"| markets
  tenants -.->|"TenantCreated<br/>TenantSuspended<br/>TenantReactivated"| trading
  tenants -.->|TenantCreated| payments
  tenants -.->|TenantCreated| marketdata
  markets -.->|"MarketOpened<br/>MarketClosed<br/>MarketResolved"| trading
  markets -.->|"MarketOpened<br/>MarketClosed<br/>MarketResolved"| marketdata
  markets -.->|MarketOpened| maker
  payments -.->|"DepositSucceeded<br/>WithdrawalFailed"| trading
  trading -.->|WithdrawalRefunded| payments
  trading -.->|TradeExecuted| marketdata
  trading -.->|TradeExecuted| maker
```

Na sliki so dogodki, ki pri bralcu kaj spremenijo. audit prebere vse dogodke vseh štirih tokov
([18. Event streaming](18-event-streaming.md)).

## Polog

```mermaid
sequenceDiagram
  autonumber
  actor T as Trgovec
  participant P as payments
  participant V as payment-provider
  participant K as trading
  T->>P: POST /v1/deposits (Idempotency-Key)
  P->>P: polog je pending
  P->>V: ustvari plačilno sejo (ključ je id pologa)
  V-->>P: naslov plačilne strani
  P-->>T: 201 z naslovom
  T->>V: plača na strani ponudnika
  V->>P: podpisan webhook
  P->>V: prebere stanje seje
  P->>P: succeeded in dogodek v isti transakciji
  P-)K: DepositSucceeded
  K->>K: enkrat pripiše kredite
  T->>K: GET /v1/trading/portfolio
  K-->>T: novo stanje
```

O pologu odloči stanje, ki ga payments prebere pri ponudniku, ne vsebina webhooka. Webhook je samo povod.

| Kaj gre narobe | Kaj se zgodi |
|---|---|
| webhook se izgubi | opravilo v ozadju samo prebere sejo po 1, 2, 5 in 10 minutah, nato vsakih 20 |
| ponudnik ob začetku ne odgovori | opravilo sejo ustvari pozneje z istim ključem; če je po 30 minutah še ni, polog postane `failed` |
| uporabnik zahtevo pošlje dvakrat | isti ključ vrne isti polog |
| dogodek pride dvakrat | trading ga prepozna v vhodni tabeli in ne spremeni ničesar |

## Dvig

Dvig je saga: vsak korak se potrdi v svoji storitvi, ob neuspelem izplačilu pa se bremenitev povrne.

```mermaid
sequenceDiagram
  autonumber
  actor T as Trgovec
  participant P as payments
  participant K as trading
  participant V as payment-provider
  T->>P: POST /v1/withdrawals (Idempotency-Key)
  P->>P: dvig je requested
  P->>K: bremenitev prek gRPC (ključ je id dviga)
  alt premalo kreditov
    K-->>P: zavrnjeno
    P-->>T: 409, dvig je rejected
  else krediti odšteti
    K-->>P: potrjeno
    P-->>T: 202, dvig je debited
    P->>V: izplačilo (ključ je id dviga)
    alt izplačilo uspe
      V-->>P: plačano
      P->>P: paid_out
    else izplačilo spodleti
      V-->>P: zavrnjeno
      P->>P: failed
      P-)K: WithdrawalFailed
      K->>K: enkrat vrne kredite
      K-)P: WithdrawalRefunded
      P->>P: refunded
    end
  end
```

| Kaj gre narobe | Kaj se zgodi |
|---|---|
| odgovor na bremenitev se izgubi | dvig ostane `requested`, opravilo vpraša znova z istim ključem; trading vrne prvi izid |
| trading ni dosegljiv in ni bilo poslano nič | dvig je `rejected`, odgovor `503` z `Retry-After` |
| ponudnik ne sprejema izplačil | dvig ostane `debited`, opravilo poskuša po 5 s, nato vsakič dvakrat pozneje, do 5 minut |
| izplačilo je morda že nastalo | nikoli se ne opusti, samo ponovi z istim ključem, sicer bi bil uporabnik plačan dvakrat |
| odgovor uporabniku se izgubi | stran to pove, isti znesek pa vrne prvi dvig ([15](15-graficni-vmesnik.md)) |

## Trg

```mermaid
stateDiagram-v2
  [*] --> draft: skrbnik napiše osnutek
  draft --> opening: skrbnik odpre
  opening --> draft: premalo kreditov
  opening --> open: trading vzame financiranje
  open --> closed: čas zaprtja ali skrbnik
  closed --> resolved: DA, NE ali INVALID
  resolved --> [*]
```

```mermaid
sequenceDiagram
  autonumber
  actor S as Skrbnik
  actor T as Trgovec
  participant M as markets
  participant K as trading
  participant B as market-maker
  S->>M: POST /v1/markets/{id}/open
  M->>M: opening
  M->>K: financiranje (ključ je id trga)
  K->>K: krediti skrbnika gredo na račun bota
  K-->>M: financirano
  M->>M: open in dogodek v isti transakciji
  M-->>S: trg je odprt
  M-)B: MarketOpened
  B->>K: prebere knjigo in postavi ponudbe
  loop dokler je trg odprt
    T->>K: POST /v1/trading/orders
    K->>K: delnice, krediti in dogodek v eni transakciji
    K-->>T: posel
    K-)B: TradeExecuted
    B->>K: nove ponudbe
  end
  M->>M: ob času zaprtja closed
  M-)K: MarketClosed, ponudbe se umaknejo
  S->>M: POST /v1/markets/{id}/resolve
  M-)K: MarketResolved
  K->>K: poravnava vseh v eni transakciji
```

| Kaj gre narobe | Kaj se zgodi |
|---|---|
| odgovor na financiranje se izgubi | trg ostane `opening`; opravilo ponovi isti klic po 2, 4, 8 s in tako naprej do 5 minut |
| bot zgreši dogodek | vsakih 30 s pregleda vse odprte trge |
| ponudba bota temelji na stari knjigi | trading jo zavrne z `409 stale_sequence`, bot knjigo prebere znova |
| `MarketClosed` in `MarketResolved` prideta v napačnem vrstnem redu | dogodek nosi različico trga, starejša ne spremeni ničesar |
| vračila pri INVALID se ne izidejo s knjigo | ne spremeni se nič, dogodek se odloži med parkirane |
