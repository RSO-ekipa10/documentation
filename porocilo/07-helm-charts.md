# 7. Helm charts

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ✓ narejeno; v AKS je nameščenih vseh štirinajst chartov, prvih dvanajst od 25. 12. 2026, zadnja dva od 26. 12. 2026 |

## Zahteva

Uporabite Helm Charts za upravljanje namestitev Kubernetes.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Helm charti za mikrostoritve | ✓ | mapa `helm/` v vsakem repozitoriju |
| Konfiguracija za okolji dev in prod | ✓ | `values.yaml`, `values-dev.yaml`, `values-prod.yaml` |
| Namestitev in posodobitev s Helm | ✓ | Argo CD chart izriše s Helmom in ga uveljavi v AKS; nameščenih je vseh štirinajst, posodobitve tečejo z vsako izdajo |

## Kaj smo naredili

Vsaka storitev in vsak del platforme ima svoj chart. Chart storitve ustvari Deployment, Service, ConfigMap,
NetworkPolicy in preizkus, ki pokliče sondo zdravja. NetworkPolicy je privzeto izklopljena in v `values-prod.yaml`
vklopljena ([10](10-vecnajemnistvo.md)). Storitve s ključi, ki se berejo med delovanjem, dobijo še drugo ConfigMap, trading
pa Service brez lastnega naslova (headless) za gRPC. Deli platforme okrog uradnih chartov dodajo svoje nastavitve: broker
okrog charta NATS, observability okrog chartov Fluent Bit, Loki, Prometheus, Tempo in Grafana, gateway ob chartih Traefik in
cert-manager.

V gručo charte namesti Argo CD. Ukaza `helm upgrade` za storitve ne poganja nihče: Argo CD chart izriše s Helmom,
uveljavi izid in požene preizkus ([6. Cevovod CI/CD](06-cevovod-ci-cd.md)). Tudi seznam vsega, kar teče, je majhen
chart: mapa `apps/` v repozitoriju [deployments](https://github.com/RSO-ekipa10/deployments) za vsako storitev naredi
eno aplikacijo Argo CD.

## Kako deluje

**Namestitev in posodobitev brez ukaza `helm upgrade`.** Chart, vrednosti in izrisani objekti so isti. Drugo je, kdo
požene Helm in kje je zapisana zgodovina:

| Z ukazi Helm | Pri nas |
|---|---|
| `helm upgrade --install -f values-prod.yaml --set-string ...` | Argo CD izriše chart z `values-prod.yaml` in parametri iz `apps/versions/<storitev>.yaml` ter uveljavi izid |
| nova različica: isti ukaz z drugimi vrednostmi | nov commit v `deployments`, ki ga zapiše cevovod storitve |
| `--wait` | Argo CD počaka, da so novi podi pripravljeni, največ sedem minut |
| `helm test` | isti pod s preizkusom, ki ga Argo CD požene po vsaki uskladitvi |
| `helm history` | zgodovina datoteke `apps/versions/<storitev>.yaml` v Gitu |
| `helm rollback` | commit, ki vrne prejšnjo datoteko; po neuspelem preizkusu ga naredi workflow `rollout` |

V gruči zato ni izdaj Helm: `helm list` pokaže samo Argo CD, ki ga namestimo neposredno s Helmom
([`argocd/install.sh`](https://github.com/RSO-ekipa10/deployments/blob/main/argocd/install.sh)). Zahtevo razumemo kot
pakiranje, vrednosti po okoljih ter namestitev in posodobitev iz chartov; vse to dela Helm. Če bi zahteva pomenila
izdajo Helm v gruči, je pri storitvah ni.

**Charti ostajajo uporabni tudi brez Argo CD.** Preizkus in opravilo za postavitev baz imata obe anotaciji, za Helm in
za Argo CD. Enako ima preizkus brokerja, ki ga Argo CD požene po uskladitvi (PostSync): naredi začasen tok, vanj
objavi sporočilo in ga prebere nazaj. Skupni cevovod ohranja tudi opravilo `deploy`, ki chart namesti neposredno s `helm upgrade` in
`helm test`. Noben repozitorij ga ne uporablja; za vrnitev na ta način bi storitev potrebovala še svojo prijavo v
Azure.

**Zgradba chartov.**

- **Vrednosti po okoljih.** `values.yaml` ima privzete vrednosti, `values-dev.yaml` in `values-prod.yaml` le razlike:
  v razvoju na primer brez NetworkPolicy in z manjšimi diski, v produkciji z NetworkPolicy in stopnjo beleženja `info`.
  Vsaka vrednost ima v komentarju razlog. Javni naslov v `values-prod.yaml` manjka namenoma: doda ga cevovod ob izdaji
  ([14](14-upravljanje-s-konfiguracijo.md)).
- **Shema vrednosti.** `values.schema.json` zavrne neznane ključe in napačne vrednosti (na primer povzetek slike,
  ki to ni, ali geslo namesto imena ključa), preden Helm sploh kaj izriše. Pri database skripta `schema-refusals.sh`
  preveri, da shema napačne vrednosti res zavrne.
- **Slika po povzetku.** Deployment uporabi `repository@digest`, ko je povzetek nastavljen; cevovod ga zapiše v
  različico za sliko, ki jo je pravkar zgradil.
- **Viri.** Vsak zabojnik ima zahtevo (request) za CPU in pomnilnik ter omejitev pomnilnika; omejitve CPU ni, ker bi
  samo upočasnjevala.
- **Replike in prekinitve.** Chart prehoda v produkciji zažene dve repliki oauth2-proxy in takrat doda
  PodDisruptionBudget (`minAvailable: 1`) ter posodablja brez dodatnega poda (`maxSurge: 0`, `maxUnavailable: 1`); z eno
  repliko najprej zažene novi pod. Traefik dobi isto prek vrednosti uradnega charta, enako dve repliki imata markets in
  trading ([13](13-izolacija-in-toleranca-napak.md)). Na majhnem vozlišču tretji pod med posodobitvijo ne bi imel
  prostora ([23](23-api-gateway.md)).
- **Samodejno skaliranje.** Chart market-data v produkciji doda HorizontalPodAutoscaler z enim do dvema podoma. Cilj je
  120 % rezerviranega procesorja, torej 30 tisočink jedra na pod: drugi pod se zažene, ko prvi porabi več kot približno
  33 tisočink, in se ustavi, ko je pet minut dovolj eden. Deployment takrat nima števila replik, da ga Argo CD ne vrača
  nazaj. Več kot dveh podov ne dopuščajo povezave do baze. audit se zna skalirati po zaostanku
  dogodkov, a je to vklopljeno samo za prikaz ([18](18-event-streaming.md)).
- **Podatki preživijo napako v Gitu.** Pri `database`, `broker` in `observability` Argo CD objektov nikoli ne izbriše,
  tudi če kdo odstrani njihovo datoteko z različico. V lokalnem preizkusu sta po odstranitvi aplikacije `database`
  strežnik in njegov disk ostala.

## Analiza

- **Helm namesto golih manifestov ali Kustomize.** Goli manifesti bi za dve okolji pomenili podvojene datoteke.
  Kustomize prekrije manifeste brez predlog, nima pa parametrov in sheme, ki bi napačno vrednost zavrnila. Uradne
  komponente (NATS, Traefik, Loki, Prometheus, Tempo, Grafana) se tako ali tako razširjajo kot charti.
- **Argo CD namesto izdaj Helm.** Odpovedali smo se `helm history` in `helm rollback`, zgodovina in vrnitev pa sta zdaj
  commita, ki ju vidi vsak brez dostopa do gruče. Namestitev tudi ni vezana na to, da gruča teče v trenutku
  združitve. Flux bi izdaje Helm ohranil; ostaja izhod, če bi jih potrebovali. Cena: preizkus potrebuje še anotacijo
  za Argo CD, brez katere ne bi tekel, zato jo cevovod zahteva.
- **Uradni charti kot odvisnosti** namesto lastnih manifestov za NATS ali Loki: posodobitev je sprememba različice v
  `Chart.yaml`, mi pa vzdržujemo le svoje vrednosti. Odvisnosti so pripete na točno različico in shranjene v
  repozitoriju, zato cevovod ne potrebuje omrežja zanje.
- **Procesor kot merilo za market-data.** Njeno delo so branja, ta pa porabijo procesor; zaostanek dogodkov tega ne bi
  pokazal. Cena: pri enem podu posodobitev brez dodatnega poda (`maxSurge: 0`) za nekaj sekund ustavi branje cen, drugi
  pod pa lahko čaka na novo vozlišče.
- **Shema vrednosti** stane nekaj vrstic JSON, prepreči pa napake, ki bi se sicer pokazale šele v gruči.

## Dokazi

- **AKS:** [prva namestitev](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735) je iz istih chartov v dobrih
  štirih minutah po namestitvi Argo CD postavila dvanajst naših delov, Traefik in cert-manager;
  [posodobitev storitve tenants](https://github.com/RSO-ekipa10/deployments/actions/runs/51826607408) je bila commit v
  `deployments` ([6](06-cevovod-ci-cd.md#dokazi)).
  Charta market-data in observability je Argo CD namestil 26. 12. 2026; oba sta zdrava in sta prestala svoj preizkus.
- `helm lint` in `helm template` z vrednostmi dev in prod v vsakem pull requestu storitve.
- Workflow [`check`](https://github.com/RSO-ekipa10/deployments/actions/workflows/check.yml) v `deployments` ob vsaki
  izdani različici izriše vse aplikacije z istimi charti, commiti in parametri kot Argo CD in jih preveri proti shemam
  Kubernetes.
- Namestitev, posodobitev in vrnitev chartov z Argo CD v lokalnem Kubernetesu: tabela v
  [6. Cevovod CI/CD](06-cevovod-ci-cd.md#dokazi).
- gateway: `tests/drift/replicas.test.ts` izriše chart z vrednostmi prod in preveri dve repliki oauth2-proxy,
  PodDisruptionBudget, ki izbere natanko njune pode, in posodobitev brez presežka; z vrednostmi dev in privzetimi eno
  repliko brez PodDisruptionBudget. Za Traefik preveri iste nastavitve v vrednostih uradnega charta.
- **Samodejno skaliranje v AKS**, 27. 12. 2026. Iz market-data smo tri minute brali 25-krat na sekundo:

  | Ura | Dogodek |
  |---|---|
  | 17.19.57 | začetek branj |
  | 17.21.41 | poraba 208 % rezerviranega procesorja (meja je 120 %), zahtevan je drugi pod |
  | 17.21.44 | drugi pod je pripravljen |
  | 17.22.57 | konec branj |

  Na vseh 4441 branj je storitev odgovorila z `200`, na 95 % v največ 44 ms. Od začetka obremenitve do zahteve za drugi pod je
  minilo 104 s, ker meritve porabe zamujajo. Drugi pod se po obremenitvi ustavi, ko pet minut zadošča eden.
- Charti: [tenants/helm](https://github.com/RSO-ekipa10/tenants/tree/main/helm),
  [broker/helm](https://github.com/RSO-ekipa10/broker/tree/main/helm),
  [observability/helm](https://github.com/RSO-ekipa10/observability/tree/main/helm),
  [deployments/apps](https://github.com/RSO-ekipa10/deployments/tree/main/apps).

## Omejitve in naslednji koraki

- Okolje staging ni predvideno: produkcija je edino okolje v gruči, razvoj teče lokalno.
