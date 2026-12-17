# 24. IAM, OAuth2, OIDC

| Obvezna | Točke | Stanje |
|---|---|---|
| dodatno | 4 | ✓ narejeno |

## Zahteva

Uporabite sistem za upravljanje identitet in dostopa (IAM).

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Rešitev IAM za upravljanje dostopov | ✓ | Keycloak 26, repozitorij [identity](https://github.com/RSO-ekipa10/identity) |
| OAuth2 za avtorizacijo dostopa do API-jev | ✓ | žetoni dostopa, preverjeni na prehodu in v vsaki storitvi |
| OpenID Connect za prijavo in podatke o uporabniku | ✓ | tok avtorizacijske kode s PKCE v spletnem vmesniku |
| Prijava uporabnika in dodelitev pravic | ✓ | vloge v organizaciji, ki jih določa tenants |

## Kaj smo naredili

Keycloak z realmom `chance`, ki se ob prvem zagonu uvozi iz datoteke `realm/chance-realm.json`. Slika ima realm
vgrajen, skrivnosti pa so v datoteki le označbe `${...}`, ki jih ob zagonu napolni okolje.

## Kako deluje

**Odjemalci.**

| Odjemalec | Vrsta | Tok | Za kaj |
|---|---|---|---|
| `web` | javni | avtorizacijska koda s PKCE (S256) | prijava uporabnikov v spletni vmesnik |
| `tenants` | zaupni | client credentials | edini sme upravljati organizacije in uporabnike (Admin API) |
| `payments`, `markets`, `market-maker` | zaupni | client credentials | klici notranjega API-ja trading; brez skrbniških pravic |
| `tenants-markets` | zaupni | client credentials | klic tenants → markets ob pridružitvi prek deljene povezave |

**Organizacije in vloge.**
- Vsaka organizacija Chance je organizacija v Keycloaku (alias je id najemnika) s skupinama `tenant-admin` in
  `trader`. Uporabnik je lahko član več organizacij.
- Spletni vmesnik ob prijavi zahteva obseg `chance-organization:<alias>`, zato je v žetonu natanko ena organizacija in
  njena skupina. `platform-admin` je vloga realma.
- O članstvih odloča baza storitve tenants; tenants Keycloak uskladi z ozadnim delavcem, zato nobena uporabnikova
  zahteva ne čaka na Keycloak.

**Registracija in potrditev naslova.**
- Kdorkoli se lahko registrira na Keycloakovi strani; odjemalec jo odpre neposredno s parametrom `prompt=create`.
- Realm zahteva potrditev e-naslova (`verifyEmail`): obrazec za registracijo nima polja za geslo, Keycloak pošlje
  povezavo na vpisani naslov in šele po njej uporabnik izbere geslo. `email_verified` v žetonu je `true` šele od
  takrat, storitev tenants pa dovoli ustvariti organizacijo samo uporabniku s potrjenim naslovom.
- Poštni strežnik je nastavitev: gostitelj, vrata, pošiljatelj, šifriranje in prijava pridejo iz okolja
  (`SMTP_...`), v datoteki realma so le označbe. Preverjanje realma zavrne zapisanega gostitelja ali prijavo in vsak
  dodaten ključ (na primer razhroščevalni izpis, ki bi v dnevnik zapisal povezave iz pošte).
- Zagonski skript zavrne nastavitve, ki bi jih Keycloak ob zagonu sprejel in bi odpovedale šele pri prvem sporočilu:
  stikalo, ki ni natanko `true` ali `false` (napaka pri tipkanju bi tiho izklopila TLS), neveljavna vrata,
  pošiljatelj, ki ni goli naslov, prijava brez TLS.
- Lokalno pošto prestreže Mailpit, zato registracija na razvojnem računalniku ne pošlje ničesar ven.

**Varnostne nastavitve.** TLS za zunanje zahteve, zaščita pred ugibanjem gesel (brute force), gesla vsaj 12 znakov,
žeton dostopa velja 5 minut, žeton za osvežitev se lahko uporabi enkrat, brez žetonov offline.

**Preverjanje realma.** `src/realm-check.ts` ob vsakem testu preveri datoteko realma: dovoljeni so le znani odjemalci,
vsak z natanko določenimi tokovi, obsegi in preslikovalniki (mappers). Preslikovalnik, ki bi v žeton lahko zapisal
`platform-admin` ali organizacijo, gradnjo ustavi.

## Analiza

- **Keycloak namesto Azure AD (Entra ID).** Keycloak teče v gruči, je odprtokoden in podpira organizacije (več
  najemnikov z ločenimi člani in vlogami), kar je jedro naše zasnove. Z Entra ID bi bili vezani na imenik univerze in
  bi organizacije modelirali sami. Cena: Keycloak vzdržujemo in ga varnostno posodabljamo sami.
- **Ena organizacija v žetonu.** Žeton z vsemi organizacijami bi storitve prisilil, da izberejo pravo iz zahteve, kar
  je lahko ponarediti. Z eno organizacijo v žetonu je najemnik vedno tisti, za katerega se je uporabnik prijavil;
  preklop pomeni novo prijavo.
- **Vloge v skupinah organizacije, ne v vlogah realma.** Vloga realma bi veljala v vseh organizacijah uporabnika;
  skrbnik ene organizacije bi bil skrbnik vseh.
- **Kratek žeton dostopa** (5 minut) omeji škodo ukradenega žetona; obnova z enkratnim žetonom za osvežitev pokaže
  ponovno uporabo ukradenega žetona.

## Dokazi

- Testi preverjanja realma v identity in integracijski test, ki zažene pravo sliko in preveri realm.
- Integracijski test registracije: prek Keycloakovega obrazca registrira novo osebo, v Mailpitu prebere potrditveno
  sporočilo s povezavo v realm in preveri, da račun do povezave nima ne potrjenega naslova ne gesla.
- Prijava, preklop organizacije in strani po vlogah v spletnem vmesniku.

## Omejitve in naslednji koraki

- Pošiljanje e-pošte zahteva strežnik SMTP v produkciji: brez nastavljenih `SMTP_HOST` in `SMTP_FROM` se Keycloak
  tam ne zažene. Ponudnik pošte še ni izbran.
- Spletni vmesnik še nima gumba za registracijo; do takrat vodi do nje povezava na Keycloakovi prijavni strani.
- Ponastavitev gesla po pošti in prijava z Googlom še nista vključeni.
- Potrditveno sporočilo ima Keycloakovo privzeto besedilo, brez opozorila za osebo, ki se ni registrirala sama.
