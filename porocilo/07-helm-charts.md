# 7. Helm charts

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ◐ charti so, v gruči še niso nameščeni |

## Zahteva

Uporabite Helm Charts za upravljanje namestitev Kubernetes.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Helm charti za mikrostoritve | ✓ | mapa `helm/` v vsakem repozitoriju |
| Konfiguracija za okolji dev in prod | ✓ | `values.yaml`, `values-dev.yaml`, `values-prod.yaml` |
| Namestitev in posodobitev s Helm | ◐ | `helm upgrade --install` v namestitvenem koraku cevovoda; v gruči še ni tekel |

## Kaj smo naredili

Vsaka storitev in vsak del platforme ima svoj chart. Chart storitve ustvari Deployment, Service, ConfigMap,
NetworkPolicy in preizkus `helm test`, ki pokliče sondo zdravja. Deli platforme okrog uradnih chartov dodajo svoje
nastavitve: broker okrog uradnega charta NATS, observability okrog chartov Fluent Bit, Loki, Prometheus in Grafana,
gateway ob chartih Traefik in cert-manager, ki ju z vrednostmi iz repozitorija namesti cevovod.

## Kako deluje

- **Vrednosti po okoljih.** `values.yaml` ima privzete vrednosti, `values-dev.yaml` in `values-prod.yaml` le razlike:
  v razvoju na primer brez NetworkPolicy in z manj pomnilnika, v produkciji z NetworkPolicy, javnim naslovom in
  stopnjo beleženja `info`. Vsaka vrednost ima v komentarju razlog.
- **Shema vrednosti.** `values.schema.json` zavrne neznane ključe in napačne vrednosti (na primer sliko brez
  povzetka ali geslo namesto imena ključa), preden Helm sploh kaj izriše. Skripta `schema-refusals.sh` preveri, da
  shema napačne vrednosti res zavrne.
- **Slika po povzetku.** Deployment uporabi `repository@digest`, ko je povzetek nastavljen; cevovod ga nastavi na
  sliko, ki jo je pravkar zgradil.
- **Viri.** Vsak zabojnik ima zahtevo (request) za CPU in pomnilnik ter omejitev pomnilnika; omejitve CPU ni, ker bi
  samo upočasnjevala.
- **Replike in prekinitve.** Chart prehoda v produkciji zažene dve repliki oauth2-proxy in takrat doda
  PodDisruptionBudget (`minAvailable: 1`) ter posodablja brez dodatnega poda (`maxSurge: 0`, `maxUnavailable: 1`); z
  eno repliko najprej zažene novi pod. Traefik dobi isto prek vrednosti uradnega charta. Na majhnem vozlišču tretji
  pod med posodobitvijo ne bi imel prostora ([23](23-api-gateway.md)).
- **Namestitev.** Cevovod požene `helm upgrade --install --rollback-on-failure --wait` in nato `helm test`. Neuspešen
  preizkus vrne izdajo na prejšnjo revizijo (`helm rollback`).

## Analiza

- **Helm namesto golih manifestov ali Kustomize.** Goli manifesti bi za dve okolji pomenili podvojene datoteke.
  Kustomize prekrije manifeste brez predlog, nima pa izdaj, zgodovine revizij in vrnitve, ki jih Helm da z ukazom
  `helm rollback`, niti preizkusov `helm test`. Uradne komponente (NATS, Traefik, Loki, Prometheus, Grafana) se tako
  ali tako razširjajo kot charti.
- **Uradni charti kot odvisnosti** namesto lastnih manifestov za NATS ali Loki: posodobitev je sprememba različice v
  `Chart.yaml`, mi pa vzdržujemo le svoje vrednosti. Odvisnosti so pripete na točno različico in shranjene v
  repozitoriju, zato cevovod ne potrebuje omrežja zanje.
- **Shema vrednosti** stane nekaj vrstic JSON, prepreči pa napake, ki bi se sicer pokazale šele v gruči.

## Dokazi

- `helm lint` in `helm template` z vrednostmi dev in prod v vsakem pull requestu.
- gateway: `tests/drift/replicas.test.ts` izriše chart z vrednostmi prod in preveri dve repliki oauth2-proxy,
  PodDisruptionBudget, ki izbere natanko njune pode, in posodobitev brez presežka; z vrednostmi dev in privzetimi eno
  repliko brez PodDisruptionBudget. Za Traefik preveri iste nastavitve v vrednostih uradnega charta.
- Charti: [tenants/helm](https://github.com/RSO-ekipa10/tenants/tree/main/helm),
  [broker/helm](https://github.com/RSO-ekipa10/broker/tree/main/helm),
  [observability/helm](https://github.com/RSO-ekipa10/observability/tree/main/helm).

## Omejitve in naslednji koraki

- Prva namestitev in posodobitev v gruči AKS ([8. Namestitev v oblak](08-namestitev-v-oblak.md)).
- Okolje staging ni predvideno: produkcija je edino okolje v gruči, razvoj teče lokalno.
