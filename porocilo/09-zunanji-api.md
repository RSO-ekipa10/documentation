# 9. Zunanji API

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 4 | ✓ narejeno |

## Zahteva

V aplikacijo integrirajte vsaj en zunanji API.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Zunanji API v eni od mikrostoritev | ✓ | payments bere menjalne tečaje iz [ExchangeRate-API](https://www.exchangerate-api.com) in kliče plačilni ponudnik [payment-provider](https://github.com/RSO-ekipa10/payment-provider) |
| Ustrezna potrditev verodostojnosti | ✓ | pri obeh ključ API v glavi `Authorization`; webhooki ponudnika podpisani s HMAC-SHA256 |

## Kaj smo naredili

Payments uporablja dva zunanja API-ja.

**Menjalni tečaji.** Krediti so centi evra. Kdor razmišlja v drugi valuti, v denarnici pod stanjem vidi, koliko je to približno
vredno v dolarjih, funtih in frankih. Tečaje daje ExchangeRate-API, javna storitev, ki ni naša. Prikaz je samo informativen,
vsa plačila ostanejo v evrih.

**Plačilni ponudnik.** Pologi in dvigi kreditov gredo prek plačilnega ponudnika. Ponudnik je ločena aplikacija z lastnim repozitorijem,
lastno sliko in lastno namestitvijo, zunaj storitev Chance. Njegov API je oblikovan po vzoru znanih plačilnih
ponudnikov: plačilne seje (checkout sessions), izplačila (payouts), ključi idempotentnosti in podpisani webhooki.
Storitev payments ga uporablja prek enega adapterja, kot bi uporabljala pravega ponudnika.

## Kako deluje

**Menjalni tečaji.**
1. Zanka v ozadju vpraša ExchangeRate-API za tečaje evra (`GET /v6/latest/EUR`), ko naj bi bili po njegovih podatkih na voljo
   novi, torej približno enkrat na dan. Odgovor shrani v tabelo `shared.exchange_rates`, eno vrstico za vse pode.
2. Denarnica jih prebere z `GET /v1/exchange-rates`. Nobena zahteva uporabnika ne čaka na zunanjo storitev, ne branje
   tečajev ne polog ali dvig.
3. Klic ima časovno omejitev, ponovne poskuse in odklopnik kot vsi drugi klici payments
   ([13. Izolacija](13-izolacija-in-toleranca-napak.md)). Če spodleti, ostanejo zadnji tečaji, zanka pa poskusi znova čez 10 do 20
   minut in potem vse redkeje, do pol dneva.
4. Tečajev, starejših od enega tedna, ne pokažemo več. Odgovor je takrat `404`, denarnica pa pokaže samo evre.

Odgovor zunanje storitve preverimo, preden ga shranimo: biti mora za evro, imeti vse tri valute, tečaje med 0,2 in 5 in datum, ki
ni v prihodnosti. Starejši tečaji novejših ne zamenjajo, naslednje vprašanje pa pride najpozneje čez dva dni, karkoli odgovor obljubi.
Brez tega bi en sam napačen datum tečaje ustavil za vedno. Predolg odgovor zavrnemo, preusmeritvi pa ne sledimo, ker bi ključ
odšel drugam. Ustavljanje poda na klic ne čaka.

**Polog.**
1. Uporabnik v spletnem vmesniku vpiše znesek. payments ustvari polog v stanju `pending` in pri ponudniku plačilno
   sejo (`POST /v1/checkout-sessions` z glavo `Idempotency-Key`). Neplačanih pologov sme imeti uporabnik hkrati pet,
   organizacija pa 200; naslednji dobi `409 too_many_open_deposits`. V 24 urah sme uporabnik začeti 50 pologov in 50 dvigov,
   organizacija pa 500, ne glede na to, kako so se končali; naslednji dobi `429` in čas čakanja. Brez prve meje bi en uporabnik
   zasedel vse seje pri ponudniku. Druga varuje tok dogodkov: posrednik vsak končan polog in dvig hrani 30 dni, poln tok pa bi
   ustavil pripis kreditov vsem. Dvig, ki ga ob izpadu storitve trading ni bilo mogoče poslati, ni dogodek in šteje samo eno
   uro, da kratek izpad nikomur ne porabi dneva.
2. Brskalnik gre na ponudnikovo plačilno stran in uporabnik plača ali zavrne. Stran pokaže znesek, metapodatke pod
   berljivimi oznakami (`depositId` kot "Deposit ID") in koliko časa je seja še odprta ("Closes in 30 minutes"), ne
   ure, ker ne pozna časovnega pasu kupca. Za sejo, ki ni več odprta, stran vrne `409` s povezavo nazaj v trgovino.
3. Ponudnik pošlje kratek podpisan webhook. payments preveri podpis, nato sejo prebere nazaj in odloči po stanju, ki
   ga prebere, ne po vsebini webhooka.
4. Polog postane `succeeded`, payments objavi `DepositSucceeded`, trading kredite pripiše.
5. Če se webhook izgubi, payments sejo prebere sam: po 1, 2, 5 in 10 minutah, nato vsakih 20.

**Dvig** je saga: trading najprej odšteje kredite (bremenitev), nato payments pri ponudniku ustvari izplačilo. Če
izplačilo spodleti, payments objavi `WithdrawalFailed` in trading kredite vrne ([13. Izolacija](13-izolacija-in-toleranca-napak.md)).
Kredite vrne samo, kadar ponudnik zavrne izplačilo samo (`400`, `422`). Vsaka druga zavrnitev, na primer med menjavo ključa, ne
pove, ali je prejšnji poskus z izgubljenim odgovorom uspel, zato ga payments ponovi z istim ključem. Da izplačila ne pozna, pove
ponudnik s kodo `payout_not_found`; navaden `404`, na primer posrednika na poti ali napačnega naslova, ne pomeni ničesar.
Enako ne odloči odgovor, v katerem se znesek ali prejemnik ne ujemata z zapisom v payments.

**Potrditev verodostojnosti.**
- Ključ za ExchangeRate-API gre samo v glavo `Authorization: Bearer` in samo prek HTTPS. Storitev ga sprejme tudi v naslovu, a bi
  tam ostal v dnevnikih in sledeh.
- Vsak klic `/v1` ponudnika nosi `Authorization: Bearer <PROVIDER_API_KEY>`. Ponudnik ključ primerja v konstantnem
  času; brez njega odgovori `401`.
- Webhook nosi glavo `Provider-Signature: t=<čas>,v1=<HMAC-SHA256 nad "<čas>.<telo>">`. payments zavrne webhook z
  napačnim podpisom ali s časom, ki je od zdajšnjega oddaljen več kot 5 minut (zaščita pred ponovnim pošiljanjem).
  Klic brez telesa se preveri kot prazno telo in dobi `401`, ne napake strežnika.
- Oba ključa in skrivnost za podpis so v Kubernetes Secret, nikoli v vrednostih charta ali v dnevnikih.

## Analiza

- **Zunanji storitvi ne zaupamo.** ExchangeRate-API je edini del aplikacije, ki ga ne moremo popraviti sami. Zato je izbran tako, da
  aplikacija brez njega dela naprej: če ga ni, manjka ena vrstica v denarnici.
- **Tečaji v ozadju, ne ob vsakem obisku.** Brezplačni paket dovoli 1500 klicev na mesec. Ob branju pri vsakem obisku denarnice bi
  jih porabili po 1500 obiskih, uporabnik pa bi vsakič čakal na tujo storitev. Zdaj jih porabimo približno 30, ne glede na število
  uporabnikov in podov. Cena je, da so tečaji lahko stari en dan, kar je za okviren prikaz dovolj.
- **Simulirani ponudnik namesto pravega.** Krediti nimajo realne vrednosti, pravi ponudnik pa zahteva registracijo
  podjetja. Lasten ponudnik omogoča tudi tisto, česar testni način pravega ne da zanesljivo: izplačila zavrne na
  zahtevo (`PUT /v1/test-mode`), zato lahko kompenzacijo dviga pokažemo kadarkoli. Ker je API oblikovan kot pri
  pravem ponudniku, bi zamenjava spremenila le adapter v payments, ne tokov.
- **Webhook je samo namig.** Webhook lahko pride dvakrat, prepozno, v napačnem vrstnem redu ali sploh ne. Zato
  payments stanje vedno prebere pri ponudniku in ima ozadno opravilo, ki preveri seje brez webhooka.
- **Idempotentnost.** Ključ `Idempotency-Key` (id pologa ali dviga) pomeni, da ponovljen klic po izgubljenem odgovoru
  ne ustvari druge seje in ne izplača dvakrat.
- **Cena.** Lastnega ponudnika vzdržujemo sami, njegovo obnašanje pa je le približek pravega.

## Dokazi

- Testi odjemalca za tečaje (`tests/adapters/exchange-rate-client.test.ts` v payments): napačni odgovori, preusmeritev, molk,
  izpad in ključ, ki se ne pokaže v nobeni napaki.
- Testi celotne storitve ob izpadih (`tests/outages.test.ts`): pologi in dvigi delajo, ko storitev s tečaji molči, in tečaji
  ostanejo, ko je ni več.
- Testi adapterja v payments in testi ponudnika (podpis, idempotentnost, stanja sej in izplačil).
- Testi plačilne strani v payment-provider (`tests/web/checkout-page.test.ts`) in webhooka v payments
  (`tests/web/webhook-api.test.ts`, tudi klic brez telesa).
- Polog in dvig v spletnem vmesniku: plačilna stran ponudnika in vrnitev v denarnico.
- **Tečaji v AKS**, 28. 12. 2026. Poskusni pod nove različice payments je ob 9.50.14 vprašal ExchangeRate-API in shranil tečaje dneva.
  Pod, ki ga je minuto pozneje zamenjal, je prebral iste, zato je bil za oba dovolj en klic. Ob 9.53 je denarnica trgovca z 8.889 krediti pokazala
  `USD 95.10`, `GBP 74.37` in `CHF 82.05`, kar se ujema z odgovorom `GET /v1/exchange-rates`; brez prijave ta pot vrne `401`.

  ![Denarnica z vrednostjo v drugih valutah](slike/denarnica-valute.png)

## Omejitve in naslednji koraki

- Tečaji brezplačnega paketa so po pogojih ponudnika primerni samo za okviren prikaz, zato po njih nikoli ne preračunamo plačila.
- Ponudnik hrani stanje v pomnilniku (zaključeno sejo in izplačilo še najmanj eno uro, da ju payments lahko prebere): po ponovnem
  zagonu ne pozna starih sej. payments tako sejo obravnava kot
  izgubljeno in polog zaključi kot neuspešen. Tako se lahko konča tudi že plačan polog, če se ponudnik znova zažene, preden
  payments izve za plačilo. Pravi ponudnik svoje seje hrani.
