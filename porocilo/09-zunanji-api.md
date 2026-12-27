# 9. Zunanji API

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 4 | ✓ narejeno |

## Zahteva

V aplikacijo integrirajte vsaj en zunanji API.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Zunanji API v eni od mikrostoritev | ✓ | payments kliče plačilni ponudnik [payment-provider](https://github.com/RSO-ekipa10/payment-provider) |
| Ustrezna potrditev verodostojnosti | ✓ | ključ API v glavi `Authorization`, webhooki podpisani s HMAC-SHA256 |

## Kaj smo naredili

Pologi in dvigi kreditov gredo prek plačilnega ponudnika. Ponudnik je ločena aplikacija z lastnim repozitorijem,
lastno sliko in lastno namestitvijo, zunaj storitev Chance. Njegov API je oblikovan po vzoru znanih plačilnih
ponudnikov: plačilne seje (checkout sessions), izplačila (payouts), ključi idempotentnosti in podpisani webhooki.
Storitev payments ga uporablja prek enega adapterja, kot bi uporabljala pravega ponudnika.

## Kako deluje

**Polog.**
1. Uporabnik v spletnem vmesniku vpiše znesek. payments ustvari polog v stanju `pending` in pri ponudniku plačilno
   sejo (`POST /v1/checkout-sessions` z glavo `Idempotency-Key`).
2. Brskalnik gre na ponudnikovo plačilno stran in uporabnik plača ali zavrne. Stran pokaže znesek, metapodatke pod
   berljivimi oznakami (`depositId` kot "Deposit ID") in koliko časa je seja še odprta ("Closes in 30 minutes"), ne
   ure, ker ne pozna časovnega pasu kupca. Za sejo, ki ni več odprta, stran vrne `409` s povezavo nazaj v trgovino.
3. Ponudnik pošlje kratek podpisan webhook. payments preveri podpis, nato sejo prebere nazaj in odloči po stanju, ki
   ga prebere, ne po vsebini webhooka.
4. Polog postane `succeeded`, payments objavi `DepositSucceeded`, trading kredite pripiše.
5. Če se webhook izgubi, payments sejo prebere sam: po 1, 2, 5 in 10 minutah, nato vsakih 20.

**Dvig** je saga: trading najprej odšteje kredite (bremenitev), nato payments pri ponudniku ustvari izplačilo. Če
izplačilo spodleti, payments objavi `WithdrawalFailed` in trading kredite vrne ([13. Izolacija](13-izolacija-in-toleranca-napak.md)).

**Potrditev verodostojnosti.**
- Vsak klic `/v1` ponudnika nosi `Authorization: Bearer <PROVIDER_API_KEY>`. Ponudnik ključ primerja v konstantnem
  času; brez njega odgovori `401`.
- Webhook nosi glavo `Provider-Signature: t=<čas>,v1=<HMAC-SHA256 nad "<čas>.<telo>">`. payments zavrne webhook z
  napačnim podpisom ali s časom, ki je od zdajšnjega oddaljen več kot 5 minut (zaščita pred ponovnim pošiljanjem).
  Klic brez telesa se preveri kot prazno telo in dobi `401`, ne napake strežnika.
- Ključ in skrivnost za podpis sta v Kubernetes Secret, nikoli v vrednostih charta ali v dnevnikih.

## Analiza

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

- Testi adapterja v payments in testi ponudnika (podpis, idempotentnost, stanja sej in izplačil).
- Testi plačilne strani v payment-provider (`tests/web/checkout-page.test.ts`) in webhooka v payments
  (`tests/web/webhook-api.test.ts`, tudi klic brez telesa).
- Polog in dvig v spletnem vmesniku: plačilna stran ponudnika in vrnitev v denarnico.

## Omejitve in naslednji koraki

- Ponudnik hrani stanje v pomnilniku: po ponovnem zagonu ne pozna starih sej. payments tako sejo obravnava kot
  izgubljeno in polog zaključi kot neuspešen. Tako se lahko konča tudi že plačan polog, če se ponudnik znova zažene, preden
  payments izve za plačilo. Pravi ponudnik svoje seje hrani.
