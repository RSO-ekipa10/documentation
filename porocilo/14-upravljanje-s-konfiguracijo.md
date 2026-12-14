# 14. Upravljanje s konfiguracijo

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ✓ narejeno |

## Zahteva

Implementirajte koncepte za upravljanje konfiguracije.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Vsi parametri z namenom in privzeto vrednostjo | ✓ | razdelek "Configuration" v README vsake storitve |
| Konfiguracija ločena od kode, spremenljiva brez prevajanja in ponovne namestitve | ✓ | okoljske spremenljivke iz ConfigMap in Secret; ključi izvajanja v nadzorovani datoteki |
| Več virov konfiguracije | ✓ | privzete vrednosti v kodi → datoteka izvajanja → okoljske spremenljivke |

## Kaj smo naredili

Ista slika teče v vsakem okolju; razlikuje se le konfiguracija. Vsaka storitev ima en modul (`src/config.ts`), ki
ob zagonu prebere in preveri vse nastavitve. Nastavitve so v treh skupinah:

| Skupina | Primeri | Vir v gruči | Sprememba |
|---|---|---|---|
| navadne nastavitve | `PORT`, `NATS_URL`, `TRADING_BASE_URL`, `AUTH_ISSUER`, `OUTBOX_POLL_MS` | ConfigMap iz vrednosti charta | ponovni zagon poda (samodejno ob spremembi) |
| skrivnosti | `DATABASE_URL`, `PROVIDER_API_KEY`, `WEBHOOK_SECRET`, `KEYCLOAK_CLIENT_SECRET` | Secret `<storitev>-env` iz organizacijske skrivnosti GitHub | ponovni zagon poda (samodejno ob spremembi) |
| ključi izvajanja | `LOG_LEVEL`, `FORCE_PAYOUT_FAILURE` (payments), `QUOTING_ENABLED` in `SPREAD_MICRO` (market-maker) | datoteka iz druge ConfigMap, priklopljena kot mapa | brez ponovnega zagona, v približno minuti |

## Kako deluje

- **Preverjanje ob zagonu.** Produkcijski zagon se ustavi s sporočilom, ki našteje vsako manjkajočo ali napačno
  nastavitev (vrednosti nikoli ne izpiše). Samo `APP_ENV=local` sme izpustiti infrastrukturo in takrat uporabi
  shrambe v pomnilniku.
- **Ključi izvajanja.** Storitev datoteko izvajanja (`runtime.json` ali vrstice `KLJUČ=vrednost`) prebere ob zagonu,
  nato jo nadzoruje in vsakih nekaj sekund prebere znova. Napačna vrednost obdrži veljavno in se zapiše kot
  opozorilo. Varnostno stikalo bota je izjema: napačna ali prazna vrednost `QUOTING_ENABLED` bota ustavi, nikoli ga
  ne zažene.
- **Sprememba v gruči.** `helm upgrade ... --set-string runtime.SPREAD_MICRO=40000` spremeni le ConfigMap izvajanja;
  kubelet osveži priklopljeno datoteko, storitev jo prebere, pod se ne zažene znova. Trajna sprememba gre v
  `values-prod.yaml` prek pull requesta.
- **Skrivnosti.** Cevovod organizacijsko skrivnost `PAYMENTS_ENV` (vrstice `KLJUČ=vrednost`) zapiše v Secret
  `payments-env`, zgoščeno vrednost pa v anotacijo poda, zato se podi znova zaženejo natanko ob spremembi.
- **Spletni vmesnik** pred zagonom prebere `/config.json`, ki ga nginx streže ob datotekah aplikacije; ista slika
  tako teče z vsakim izdajateljem žetonov.
- **Meje vrednosti** so v kodi in v `values.schema.json` charta enake, zato napačno vrednost zavrne že `helm`.

## Analiza

- **Okoljske spremenljivke se preberejo samo ob zagonu.** Zahteva pravi, da se konfiguracija spremeni brez ponovne
  namestitve. Za nastavitve, ki jih med delovanjem res spreminjamo (stopnja beleženja, prikaz napake izplačila,
  parametri bota), zato uporabimo nadzorovano datoteko iz ConfigMap. Ostale nastavitve se ne spreminjajo med
  delovanjem in ponovni zagon poda je zanje varnejši (vse se prebere enkrat in preveri skupaj).
- **Datoteka iz ConfigMap namesto konfiguracijskega strežnika.** Strežnik (na primer etcd ali Consul) bi bil še ena
  komponenta, ki mora teči, in še ena točka odpovedi. ConfigMap Kubernetes že ima, sprememba pa gre skozi Helm in Git
  kot vse ostalo.
- **Skrivnosti ločeno.** Skrivnosti niso v vrednostih charta (javni repozitorij) in ne v stanju Terraforma; cevovod
  jih zamaskira v dnevniku namestitve. Kubernetes Secret je le kodiran, ne šifriran; varnejša nadgradnja je Azure Key
  Vault prek identitete delovne obremenitve.
- **Preveri vse, ustavi takoj.** Storitev z napačno nastavitvijo se ne zažene, namesto da bi delovala napol (na primer
  vsak žeton zavrnila z 401). Sonda zagona tako pokaže napako ob namestitvi, cevovod pa izdajo vrne.

## Dokazi

- Tabele nastavitev: [payments](https://github.com/RSO-ekipa10/payments#configuration),
  [trading](https://github.com/RSO-ekipa10/trading#configuration),
  [market-maker](https://github.com/RSO-ekipa10/market-maker#configuration).
- Testi modula konfiguracije in nadzornika datoteke izvajanja (z lažno uro).

## Omejitve in naslednji koraki

- Skupna tabela parametrov vseh storitev v tem poročilu.
- Prikaz spremembe ključa izvajanja v gruči po prvi namestitvi.
