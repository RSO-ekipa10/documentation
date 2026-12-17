# 16. Serverless funkcija

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ◐ začeta |

## Zahteva

Razvijte in namestite serverless funkcijo za del aplikacije.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Azure Functions, AWS Lambda ali Google Cloud Functions | ◐ | Azure Functions (Flex Consumption), repozitorij [audit-export](https://github.com/RSO-ekipa10/audit-export) |
| Funkcija, ki se proži ob dogodku (npr. zahtevek HTTP) | ○ | sprožilec HTTP |
| Opazovanje delovanja in prilagajanje zmogljivosti glede na obremenitev | ○ | Application Insights, preizkus z obremenitvijo |

## Kaj gradimo

Izvoz revizijske sledi: skrbnik organizacije prenese revizijsko sled svoje organizacije kot eno datoteko CSV ali
JSON Lines. Funkcija s skrbnikovim žetonom bere API storitve audit stran za stranjo in sestavi datoteko.

Zaenkrat so narejene nastavitve funkcije: branje in preverjanje vseh nastavitev (naslov API-ja, največje število
vrstic, velikost strani, rok, časovne omejitve, ponovni poskusi, odklopnik) s testi.

## Zakaj ta funkcija in zakaj serverless

- **Samo bere.** Izvoz ne spremeni ničesar v Chance, zato napaka funkcije ne more pokvariti podatkov.
- **Ni na kritični poti.** Trgovanje in plačila nikoli ne čakajo nanj.
- **Obremenitev se spreminja.** Izvoz je redek, a lahko hkrati izvaža več skrbnikov in dolga datoteka traja
  nekaj sekund. To je primer, kjer se samodejno skaliranje od nič navzgor izplača in kjer se da pokazati prilagajanje
  zmogljivosti.
- **Teče zunaj gruče**, zato ne zaseda vozlišča; ko nihče ne izvaža, ne stane nič (Flex Consumption obračuna čas
  izvajanja, z mesečno brezplačno kvoto).
- **Brez skrivnosti.** Edina poverilnica je žeton klicatelja, ki ga funkcija ne shrani.

## Analiza

- **Funkcija ali še ena storitev v gruči.** Storitev v gruči bi stalno zasedala pomnilnik za opravilo, ki teče redko.
  Funkcija stane le, ko teče, cena pa je hladni zagon (prvi izvoz po mirovanju je počasnejši) in omejen čas izvajanja,
  zato ima izvoz zgornjo mejo vrstic in rok.
- **Klic prek prehoda.** Funkcija kliče javni API storitve audit, kot bi ga klical brskalnik, zato zanjo veljajo enaka
  pravila prehoda in storitve (žeton, vloga, najemnik). Funkcija ne potrebuje dostopa do omrežja gruče.

## Omejitve in naslednji koraki

1. Bralni API storitve audit (strani revizijske sledi), ki ga funkcija kliče.
2. Funkcija s sprožilcem HTTP, pretakanje datoteke, testi.
3. Namestitev na Azure (Terraform ali cevovod) in Application Insights.
4. Preizkus z obremenitvijo: več hkratnih izvozov, opazovanje števila instanc in časa odziva, prilagoditev najvišjega
   števila instanc in pomnilnika instance.
