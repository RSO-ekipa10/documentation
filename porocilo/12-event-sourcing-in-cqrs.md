# 12. Event sourcing in CQRS

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ◐ event sourcing in ponovno predvajanje narejena, ločen bralni model še ne |

## Zahteva

Implementirajte vzorca Event Sourcing in CQRS.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Event Sourcing za sledenje sprememb podatkov | ✓ | knjiga (ledger) kreditov in delnic v [trading](https://github.com/RSO-ekipa10/trading) |
| CQRS za ločena modela branja in pisanja | ◐ | v trading ločeni projekciji; samostojen bralni model market-data še ni zgrajen |
| Ponovno predvajanje dogodkov za obnovo stanja | ✓ | ukaz `npm run replay` v trading |

## Kaj smo naredili

Krediti in delnice niso shranjeni kot števila, ki se spreminjajo. Vsak premik je dogodek, dodan v knjigo, ki se ne
spreminja, samo dopolnjuje. Stanje računa in pozicije so projekcija teh dogodkov in se dajo kadarkoli znova izračunati.

## Kako deluje

**Tokovi in dogodki.**
- Vsak uporabnik ima tok `account:<uporabnik>`, vsak trg tok svojega bota `bot:<trg>`. Dogodki toka imajo različice
  1, 2, 3 in tako naprej.
- Vrste dogodkov na tokovih uporabnikov: `CreditsGranted`, `DepositCredited`, `WithdrawalDebited`,
  `WithdrawalRefunded`, `MarketFundingPaid`, `SharesBought`, `PositionSettled`, `HoldingsReturned`, `PairsRedeemed`.
  Na tokovih bota: `BotFunded`, `BotSharesSold`, `BotSettled`, `BotHoldingsReturned`, `PairsRedeemed`.
- Ti dogodki ostanejo v storitvi. Drugim storitvam trading objavi ločene, javne dogodke (`TradeExecuted`,
  `MarketSettled`, `WithdrawalRefunded`), da notranja oblika knjige ni del pogodbe.

**Pisanje.**
- Dodajanje navede različico, na kateri pričakuje tok (optimistično zaklepanje). Različica se lahko zasede samo
  enkrat; dodajanje, ki izgubi tekmo, se odloči znova iz novega stanja, po treh poskusih pa vrne `503
  concurrent_update`.
- Dogodek s poslovnim ključem (id pologa, dviga, trga) se lahko zapiše samo enkrat, zato ponovljen dogodek ali klic
  ne knjiži dvakrat.
- Sprožilec (trigger) v bazi zavrne `UPDATE`, `DELETE` in `TRUNCATE` na tabeli knjige.
- Nakup je ena transakcija: `SharesBought` na toku kupca, `BotSharesSold` na toku bota, povečanje zaporedne številke
  posla trga in `TradeExecuted` v izhodni tabeli.

**Branje.** Tabeli `accounts` in `positions` sta projekciji knjige, posodobljeni v isti transakciji kot dodajanje.
Branje stanja (portfelj, denarnica, glava strani) bere samo projekciji, ne knjige.

**Ponovno predvajanje.** `npm run replay` za vsakega najemnika prepogne dogodke vsakega toka in rezultat primerja s
shranjenima projekcijama; `--rebuild` projekciji zamenja s ponovno izračunanima. Testi primerov uporabe po vsakem
scenariju preverijo, da je projekcija enaka ponovnemu predvajanju.

## Analiza

- **Zakaj knjiga dogodkov za denar.** Pri kreditih je zgodovina pomembnejša od trenutnega stanja: vsak premik ima
  vzrok in ključ, ki prepreči dvojno knjiženje. Napako v projekciji popravimo s ponovnim izračunom, brez izgube
  podatkov. To je tudi revizijska sled, ki je ni mogoče tiho spremeniti.
- **Sinhrona projekcija.** Projekciji se posodobita v isti transakciji kot knjiga, zato uporabnik po nakupu takoj vidi
  novo stanje. Asinhrona projekcija bi bila hitrejša pri pisanju, a bi stanje za trenutek zaostajalo, kar pri denarju
  ni sprejemljivo (dvig ne sme preseči stanja).
- **Ločen bralni model za cene (CQRS).** Seznami trgov in zgodovina cen se berejo veliko pogosteje, kot se spreminjajo,
  in v drugačni obliki, kot jo potrebuje pisanje. Zato jih bo gradila storitev market-data iz dogodkov
  `MarketOpened`, `TradeExecuted` in drugih, s svojo kopijo dogodkov, iz katere bralni model kadarkoli zgradi znova.
- **Cena.** Vsak nov pogled na podatke je nova projekcija; spremembe oblike dogodkov morajo ostati združljive s starimi
  dogodki, ker se ti ne spreminjajo.
- **Meja varovala.** Sprožilec ustavi napake kode in orodij, ne pa nekoga z geslom lastnika tabele, ki bi sprožilec
  lahko odstranil. Ločena vloga za migracije in vloga, ki sme samo `SELECT` in `INSERT`, bi to luknjo zaprla.

## Dokazi

- Testi primerov uporabe trading s preverjanjem ponovnega predvajanja po vsakem scenariju.
- Integracijski test na pravem PostgreSQL: polog, povračilo ali poravnava, dostavljeni večkrat hkrati, spremenijo
  knjigo enkrat.
- `npm run replay` na bazi lokalnega prikaza.

## Omejitve in naslednji koraki

- Bralni model v market-data: seznami trgov, cene in zgodovina za grafikon, z obnovo iz lastne kopije dogodkov.
