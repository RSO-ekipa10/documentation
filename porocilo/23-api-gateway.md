# 23. API Gateway

| Obvezna | Točke | Stanje |
|---|---|---|
| dodatno | 8 | ✓ narejeno, od 25. 12. 2026 teče tudi v AKS |

## Zahteva

Implementirajte API Gateway za centralizirano upravljanje dostopa do mikrostoritev.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Prehod kot enotna vstopna točka na robu gruče | ✓ | Traefik v3, repozitorij [gateway](https://github.com/RSO-ekipa10/gateway) |
| Usmerjanje L7 po gostitelju ali poti | ✓ | HTTPRoute za vsako storitev, po predponi poti |
| Terminacija TLS | ✓ | cert-manager; v AKS s certifikatom Let's Encrypt (HTTP-01), lokalno s samopodpisanim |
| Avtentikacija in avtorizacija prek prehoda | ✓ | oauth2-proxy prek ForwardAuth: veljaven žeton na vsaki zaščiteni poti, vloga `platform-admin` na poteh skrbnika platforme (seznam organizacij, ustavitev in ponovna aktivacija) |
| Dodatna funkcionalnost (rate limiting, ...) | ✓ | omejevanje števila zahtev z glavo `RateLimit-Policy`, odstranjevanje glav, varnostne glave, časovne omejitve do storitev, metrike |
| Delovanje z več storitvami prek URL-jev | ✓ | v AKS spletna stran, Keycloak in API-ji storitev na istem javnem naslovu ([celotna aplikacija v brskalniku](08-namestitev-v-oblak.md)); vsaka pot posebej v Dockerju |

## Kaj smo naredili

Prehod je repozitorij nastavitev (Helm), ne program. Traefik bere objekte Gateway API (Gateway, HTTPRoute) in svoje
Middleware. Vsaka pot ima razred, razred pa verigo korakov, ki jih zahteva prehodi, preden pride do storitve.

```text
brskalnik / ponudnik
      | HTTPS
      v
Traefik  -- ForwardAuth (samo poti z žetonom) -->  oauth2-proxy (ključi za podpis iz Keycloaka)
      | HTTPRoute -> veriga Middleware -> Service
      v
markets, trading, market-data, tenants, payments, audit, payment-provider, identity, web
```

## Kako deluje

- **Usmerjanje.** Tabela poti v `helm/values.yaml`: predpona poti, storitev, vrata in razred. Na primer
  `/v1/trading/` gre v trading, `/` v spletni vmesnik, `/realms/chance` v Keycloak, `/checkout` na plačilno stran
  ponudnika.
- **Veriga koraka za pot z žetonom.**
  1. `strip-identity`: odstrani glave zahteve, ki poimenujejo klicatelja, da jih klicatelj ne more ponarediti, in glave
     sledi (`traceparent`), da tujec ne izbira id-ja sledi ([19](19-centralizirano-belezenje.md)).
  2. `hsts`: odgovor dobi `Strict-Transport-Security` za pol leta. Brskalnik po prvem obisku ne poskusi več navadnega
     HTTP, zato njegovih zahtev ni mogoče prestreči nešifriranih. Traefik glavo pošlje samo prek HTTPS.
  3. `headers`: odgovor dobi `Cache-Control: private, no-store`, tudi odgovori 401, 403 in 429 kasnejših korakov.
  4. `policy-*`: odgovor dobi glavo `RateLimit-Policy` z omejitvijo razreda v obliki osnutka IETF za te glave
     (`"api";q=50;w=1` je 50 zahtev v oknu ene sekunde), tudi odgovora 401 in 429.
  5. omejevanje števila zahtev: `rl-api`, strožji `rl-trading`, `rl-public`, `rl-tenant-create` in `rl-sign-up`.
  6. `auth-user` ali `auth-platform-admin`: oauth2-proxy preveri podpis, izdajatelja, občinstvo in rok žetona ter
     vlogo skrbnika platforme, kjer je zahtevana.
  7. `retry`: če se povezava s podom storitve ne vzpostavi, poskusi znova, skupaj petkrat. Ker je zadnji, ponovitev ne šteje v
     omejitev in žetona ne preverja še enkrat.
- **Vloga na prehodu.** Seznam organizacij, ustavitev in ponovno aktivacijo sme klicati samo skrbnik platforme, vsak drug
  žeton dobi `403`, preden zahteva pride do tenants. Pri zadnjih dveh je id organizacije sredi poti
  (`/v1/tenants/{id}/suspend`), zato je pravilo regularni izraz in ne predpona. Traefik izraza ne pripne na začetek in konec
  poti, zato shema vrednosti zavrne izraz brez `^` in `$`.
- **Zavrnjeno.** `/v1/internal`, `/admin` in `/realms/master` vedno vrnejo `403` (`deny-all`): notranji API-ji,
  skrbniška konzola Keycloaka in glavni realm so dosegljivi le znotraj gruče.
- **Obrazci, ki pošljejo pošto.** Registracija, stran za potrditev naslova, menjava naslova in pozabljeno geslo pošljejo sporočilo na
  naslov, ki ga lahko vpiše kdorkoli, poštni račun pa jih dovoli 500 na dan. Skript bi jih porabil v minuti, nato se ne bi mogel registrirati
  nihče. Zato imajo svoj razred `sign-up`: z enega naslova se lahko naenkrat registrira 20 ljudi, nato trije na uro. Izbira gesla
  teče po isti poti kot potrditev naslova, a se ne šteje, da nikogar ne ustavi na pol poti. Prijava ostane pri običajni omejitvi. Pot
  realma s podpičjem je zaprta, ker bi bila lahko drug zapis istega obrazca. Traefik ob vsaki spremembi svojih nastavitev začne
  šteti znova, torej tudi ob vsakem novem podu; na dan z veliko izdajami omejitev pošto zato varuje slabše.
- **TLS.** cert-manager pridobi certifikat Let's Encrypt prek izziva HTTP-01 skozi isti Gateway; HTTP se preusmeri
  na HTTPS. Javni gostitelj pride iz spremenljivke organizacije `PUBLIC_HOST`
  ([14](14-upravljanje-s-konfiguracijo.md)); v AKS je to ime, ki ga Azure da javnemu naslovu Traefika
  ([8](08-namestitev-v-oblak.md)).
- **Namestitev.** Argo CD iz repozitorija `deployments` skupaj s chartom prehoda namesti CRD-je Gateway API v1.6.3,
  cert-manager v1.21.3 in Traefik, vse na pripetih različicah in z vrednostmi iz repozitorija gateway
  ([6](06-cevovod-ci-cd.md)). Dokler CRD-jev ni, prvi poskusi ostalih delov spodletijo in Argo CD jih ponovi. Gateway
  API ostaja na v1.6.3, ker Traefik 3.7 dokumentira podporo zanjo. Skrivnosti oauth2-proxy so datoteke priklopljenega
  Secreta, ne spremenljivke okolja.
- **Omrežna pravila.** V vrednostih prod NetworkPolicy dovoli do oauth2-proxy samo Traefik in preizkus po namestitvi, sam pa se
  sme povezati le s Keycloakom, po podpisne ključe. V AKS jo uveljavlja Cilium.
- **Preizkus po namestitvi** vpraša prehod prek HTTPS: zaprta pot mora vrniti `403`, pot z žetonom brez žetona `401`, HTTP pa
  preusmeritev. Prehod brez poti ali brez preverjanja žetona zato izdaje ne prestane.
- **Javna pot do deljene povezave.** Kdor dobi povezavo do trga, morda še nima računa. Zato je
  `POST /v1/shared-markets/lookup` odprt brez žetona, a samo ta metoda na točno tej poti; žeton povezave je v telesu,
  da ne pride v dnevnike. Omejitev razreda `public` ustavi ugibanje. Sosednja notranja pot, ki tenants pove, ali
  povezava dovoli pridružitev, ostane zaprta.
- **Storitve preverijo znova.** Storitev žeton vedno preveri tudi sama in vlogo v organizaciji preveri sama; prehod
  je prva, ne edina ovira.
- **Časovne omejitve.** Traefik na povezavo čaka pol sekunde, na glave odgovora pa 30 s, in nato vrne `504`.
  Telo odgovora, ki teče po glavah, se ne prekine.
- **Metrike.** Traefik streže svoje metrike (`traefik_*`) na lastni vstopni točki `metrics`, vrata 9464. Ta ni `web`
  ne `websecure` in je ni v Service LoadBalancer, zato je ne doseže nobena pot prehoda in noben javni naslov
  ([20](20-zbiranje-metrik.md)).
- **Dve repliki v produkciji.** Traefik in oauth2-proxy tečeta vsak v dveh replikah s PodDisruptionBudget
  `minAvailable: 1`. Posodobitev najprej ustavi en pod in šele nato zažene novega (`maxSurge: 0`,
  `maxUnavailable: 1`), praznjenje vozlišča pa počaka, da je drugi pod pripravljen.

## Analiza

- **Traefik prek Gateway API** namesto Ingress: Gateway API je naslednik Ingressa, ločuje vlogi (kdo upravlja
  Gateway, kdo poti) in zna usmerjati v Service drugega imenskega prostora z izrecnim dovoljenjem (ReferenceGrant).
  Traefik ga podpira in je lahek. Kong ali Tyk bi dala več funkcij za upravljanje API-jev, a z bazo ali dodatnimi
  komponentami, ki jih ne potrebujemo.
- **oauth2-proxy prek ForwardAuth** namesto vtičnika JWT v prehodu: preverjanje žetona je ločen, preizkušen projekt,
  ki ga lahko zamenjamo, Traefik pa ne potrebuje dodatkov. Cena: še en pod in en klic na zahtevo.
- **Samo groba vloga na prehodu.** Vloga v organizaciji je v žetonu pod potjo, ki vsebuje id organizacije, in je
  oauth2-proxy ne zna prebrati. Prehod zato preveri le veljaven žeton in vlogo skrbnika platforme, storitve pa vlogo v
  organizaciji. Dvojno preverjanje stane malo in pomeni, da napaka v pravilih prehoda ne odpre storitve.
- **Zapre se ob napaki.** Če oauth2-proxy ne teče, Traefik vrne 5xx in nobena zaščitena pot ne prepusti zahteve.
- **Časovna omejitev nad proračuni storitev.** Storitev za vsak svoj klic porabi okoli 3 s na poskus in nekaj poskusov.
  30 s je več, zato počasna odvisnost najprej konča z lastnim odgovorom storitve (`503` ali `504` s kodo napake),
  `504` prehoda pa je zadnja možnost za storitev, ki obvisi. Krajša omejitev bi prekinila storitev sredi njenih
  ponovnih poskusov. Cena: obvisela storitev drži povezavo prehoda do 30 s.
- **Ponovi se samo, kar do storitve ni prišlo.** Ko odpove vozlišče, Kubernetes njegove pode še do minute šteje za žive in prehod bi
  jim pošiljal vsako drugo zahtevo. Zahteve, ki je že odšla, ne ponovimo, ker je storitev nakup ali dvig morda že opravila.
  Poskusov je pet, ker razporejevalnik naslove izmenjuje med vsemi zahtevami in lahko ponovitev spet zadene mrtvi pod. V poskusu z
  enim mrtvim naslovom od dveh in 25 zahtevami na sekundo je brez ponovitev spodletelo 54 % zahtev, s petimi poskusi 3 %. Najdaljše
  čakanje je 2,5 s, prej je bilo 5 s.
- **Metrike na ločenih vratih**, kot v storitvah: pot `/metrics` na javni vstopni točki bi bila od javnosti oddaljena
  eno napako v pravilih usmerjanja. Zajemi Prometheusa ne gredo v dnevnik dostopa in števce vstopne točke, sicer bi
  šteli kot promet.
- **Dve repliki brez dodatnega poda.** Prehod je edini vhod, zato ga izpad poda ali posodobitev ne smeta zapreti.
  Tretji pod med posodobitvijo na majhno vozlišče ne bi šel, zato se posodablja brez presežka. Z eno repliko
  oauth2-proxy najprej zažene novi pod, sicer bi bil med posodobitvijo brez preverjanja žetonov. Cena: dvakrat več
  pomnilnika za prehod, omejevanje pa šteje na repliko.
- **`RateLimit-Policy`** pove odjemalcu omejitev, preden dobi 429. Glava velja za eno repliko, veriga pa lahko nosi le
  eno, ker Middleware za glave, ki je bolj zunaj, prepiše glavo notranjega.

## Dokazi

- **AKS, javni naslov**, 25. 12. 2026: HTTP preusmeri na HTTPS (301), certifikat Let's Encrypt je prišel v prvem poskusu.
  `/` vrne 200, realm Keycloaka 200, `/v1/me` in `/v1/markets` brez žetona 401, `/admin`, `/realms/master` in
  `/v1/internal/...` 403. Odgovora 401 in 403 vrne prehod sam, zahteva do storitve sploh ne pride.
  Od 26. 12. 2026 401 brez žetona vrne tudi `/v1/market-data`.
- **Vrstni red ni pomemben.** V dnevniku
  [prve namestitve](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735) se vidi, da Traefik in prehod najprej
  nista našla CRD-jev Gateway API. Argo CD je poskusil znova in 3 minute in 39 sekund po njegovi namestitvi je bil prehod
  zdrav.
- Testi od konca do konca v Dockerju: pravi Traefik in oauth2-proxy pred testnimi storitvami; vsaka zaščitena pot brez
  žetona vrne 401, `/v1/internal` 403, omejevanje vrne 429. Vsak razred poti odgovori z `RateLimit-Policy` svoje
  omejitve, tudi z 401, zavrnjena pot brez nje (`tests/e2e/ratelimit.test.ts`); storitev, ki glave odgovora zadrži
  več kot 30 s, dobi `504` prehoda (`tests/e2e/routing.test.ts`).
- Mrtvi pod (`tests/e2e/dead-pod.test.ts`): markets ima še naslov, na katerem ni nikogar, payments pa takega, ki zahtevo sprejme in
  povezavo brez odgovora prekine. Pri markets vsako zahtevo opravi drugi pod, tudi `POST`; pri payments dobi `502` in se ne ponovi.
- Testi odstopanj (`tests/drift/chart-and-local.test.ts`): chart, izrisan z vrednostmi dev in prod, se ujema z lokalno
  postavitvijo v Dockerju (poti, prioritete, Middleware, nastavitve oauth2-proxy, različice slik, časovne omejitve);
  metrike so na lastni vstopni točki 9464, ki je LoadBalancer ne izpostavi.
- `tests/drift/replicas.test.ts`: v produkciji dve repliki Traefika in oauth2-proxy, PodDisruptionBudget z enim
  podom in posodobitev brez presežka.
- `tests/drift/chart-and-local.test.ts` preveri tudi, da je `hsts` drugi korak vsake verige in da velja pol leta.
- Lokalni Kubernetes (k3s), kjer je Argo CD iz praznega namestil prehod, cert-manager in Traefik, s samopodpisanim
  certifikatom: `/` vrne 200, HTTP preusmeri na HTTPS (301), Keycloak odgovori 200, `/v1/tenants` brez žetona 401,
  `/v1/internal` 403.
- Vlogo na poti ustavitve preizkusi `tests/e2e/routing.test.ts` tudi z drugačnim zapisom iste poti (`//`, `..`, `%73`,
  poševnica na koncu): skrbnik organizacije povsod dobi `403`, pot, ki besedo `suspend` samo vsebuje, pa ostane odprta.
- **Do oauth2-proxy pride samo Traefik**, AKS, 28. 12. 2026. Iz poda payments, ki je takrat smel pošiljati kamorkoli, je Keycloak odgovoril
  `200`, oauth2-proxy pa v štirih sekundah ne, ker povezavo zavrže NetworkPolicy. Zahteva od zunaj brez žetona gre skozi Traefik in
  dobi njegov `401`.
- **Nova različica prehoda v AKS**, 28. 12. 2026 ob 10.09. Skripta je petnajst minut štirikrat na sekundo vprašala tri poti skozi prehod.
  Vseh 10.776 zahtev je dobilo pravilen odgovor, najpočasnejša v 0,64 s. Po posodobitvi je na vsakem od
  dveh vozlišč po en pod Traefika in oauth2-proxy; prej so vsi štirje tekli na istem.
- Preizkus po namestitvi: oauth2-proxy odgovori in zavrne zahtevo brez žetona, Traefik pa navaden HTTP preusmeri na
  HTTPS.

## Omejitve in naslednji koraki

- Naslov odgovarja samo, ko je gruča vklopljena ([8](08-namestitev-v-oblak.md)).
- Omejevanje šteje po naslovu odjemalca in repliki Traefika, ne po najemniku; z dvema replikama lahko odjemalec dobi
  skozi do dvakratno omejitev. Ustvarjanje organizacij zato natančno omeji še tenants.
- Repliki prehoda sta na različnih vozliščih, kadar sta na voljo dve. To je prošnja in ne zahteva: na enem samem vozlišču se zaženeta obe,
  in ko se drugo pridruži pozneje, ju narazen postavi šele naslednja posodobitev.
- Ponovni poskus pri drugem podu v AKS še ni preizkušen. Preverjanje žetona ga nima: če odpove vozlišče z enim od podov
  oauth2-proxy, lahko del zahtev v tem času dobi `5xx`.
- Omejitev `sign-up` ustavi en naslov, ne pa tudi napada z mnogih naslovov hkrati. Proti temu pomaga le captcha, ki je v
  Keycloaku pripravljena, a izklopljena.
- Odgovori prehoda (401, 403, 429, 502, 504) niso problemi RFC 9457 kot odgovori storitev; odjemalec se odloči po statusu.
