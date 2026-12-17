# 23. API Gateway

| Obvezna | Točke | Stanje |
|---|---|---|
| dodatno | 8 | ✓ narejeno in preizkušeno lokalno |

## Zahteva

Implementirajte API Gateway za centralizirano upravljanje dostopa do mikrostoritev.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Prehod kot enotna vstopna točka na robu gruče | ✓ | Traefik v3, repozitorij [gateway](https://github.com/RSO-ekipa10/gateway) |
| Usmerjanje L7 po gostitelju ali poti | ✓ | HTTPRoute za vsako storitev, po predponi poti |
| Terminacija TLS | ✓ | cert-manager, certifikat Let's Encrypt (HTTP-01) |
| Avtentikacija in avtorizacija prek prehoda | ✓ | oauth2-proxy prek ForwardAuth: žeton in groba vloga za vsako pot |
| Dodatna funkcionalnost (rate limiting, ...) | ✓ | omejevanje števila zahtev, odstranjevanje glav, varnostne glave |
| Delovanje z več storitvami prek URL-jev | ✓ | preizkus v Dockerju; v gruči po prvi namestitvi |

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
  1. `strip-identity`: odstrani glave zahteve, ki poimenujejo klicatelja, da jih klicatelj ne more ponarediti.
  2. `headers`: odgovor dobi `Cache-Control: private, no-store`, tudi odgovori 401, 403 in 429 kasnejših korakov.
  3. omejevanje števila zahtev: `rl-api`, strožji `rl-trading`, `rl-public` in `rl-tenant-create`.
  4. `auth-user` ali `auth-platform-admin`: oauth2-proxy preveri podpis, izdajatelja, občinstvo in rok žetona ter
     vlogo skrbnika platforme, kjer je zahtevana.
- **Zavrnjeno.** `/v1/internal`, `/admin` in `/realms/master` vedno vrnejo `403` (`deny-all`): notranji API-ji,
  skrbniška konzola Keycloaka in glavni realm so dosegljivi le znotraj gruče.
- **TLS.** cert-manager pridobi certifikat Let's Encrypt prek izziva HTTP-01 skozi isti Gateway; HTTP se preusmeri
  na HTTPS.
- **Storitve preverijo znova.** Storitev žeton vedno preveri tudi sama in vlogo v organizaciji preveri sama; prehod
  je prva, ne edina ovira.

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

## Dokazi

- Testi od konca do konca v Dockerju: pravi Traefik in oauth2-proxy pred testnimi storitvami; vsaka zaščitena pot brez
  žetona vrne 401, `/v1/internal` 403, omejevanje vrne 429.
- Testi odstopanj: chart, izrisan z vrednostmi dev in prod, se ujema z lokalno postavitvijo v Dockerju (poti,
  prioritete, Middleware, nastavitve oauth2-proxy, različice slik).
- `helm test`: oauth2-proxy odgovori in zavrne zahtevo brez žetona.

## Omejitve in naslednji koraki

- V gruči še ni preverjeno, kar lokalno ni dokazljivo: certifikat, preusmeritev, NetworkPolicy, `helm test`.
- Omejevanje šteje po naslovu odjemalca in repliki Traefika, ne po najemniku.
