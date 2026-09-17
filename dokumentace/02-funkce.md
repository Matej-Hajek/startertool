# Startertool: funkce a filosofie

Dokument popisuje, k čemu startertool slouží, co umí, jak se ovládá a jaká je pravděpodobná myšlenka za jeho návrhem. Technická stavba je v [01-architektura.md](01-architektura.md).

Popis vychází ze zdrojového kódu, z historie commitů (duben až červenec 2024), z odstraněné serverové části v QuickEventu a z ověření na telefonu. Tam, kde jde o odhad záměru autora, je to výslovně uvedeno.

## 1. Účel v jedné větě

Startertool je mobilní pomůcka pro startéra na závodě v orientačním běhu. Ukazuje živou startovku z QuickEventu a u každého závodníka umožňuje zaznamenat, že vstoupil do startovního koridoru, ručně klepnutím nebo vložením čipu do vyčítací stanice. Záznam se okamžitě posílá zpět do QuickEventu.

## 2. Kontext: start v orientačním běhu

Pro pochopení funkcí je potřeba znát průběh startu, na který aplikace míří:

- Závodníci startují intervalově podle startovky. Startovní čas se v QuickEventu ukládá jako počet milisekund od startu 00 etapy (`runs.startTimeMs`).
- Před startovní čarou je koridor, typicky rozdělený na minutové úseky. Závodník do koridoru vstupuje 3 minuty před svým startem a postupně se posouvá.
- Startér v koridoru kontroluje, že závodník je na startovce, že má správný čip a že přišel včas.
- Shromaždiště (centrum závodu s QuickEventem) dnes často neví, kdo se na startu opravdu objevil. Tentýž problém popisuje [ZAMER.md](../../ZAMER.md) v části o datech ze startu.

Startertool řeší přesně toto: co startér vidí a zapíše, se hned objeví v databázi závodu jako `runs.corridorTime`, tedy čas vstupu do koridoru.

## 3. Funkce

### 3.1 Připojení k závodu

Stránka Connection (menu, položka Connection; při spuštění se otevře automaticky):

| Pole | Význam |
|---|---|
| Url | adresa SHV brokeru, výchozí `tcp://nirvana.elektroline.cz:3756` |
| User, Password | přihlášení k brokeru |
| Event path | cesta, kam QuickEvent připojil svůj závod (např. `test/qe/<závod>-<id>`) |
| API key | klíč vygenerovaný QuickEventem pro daný závod |
| Auto connect | připojit se hned po spuštění aplikace |

Tlačítko Paste vloží URL ze schránky a rozloží ji na jednotlivá pole. Celé připojení se tak dá předat jedním odkazem ve tvaru `tcp://user:password@host:port/event/path?api_key=...`. QuickEvent v nastavení služby SHV API tento odkaz zobrazoval i jako QR kód a měl tlačítko pro jeho zkopírování (commit [27d9a76b](https://github.com/Quick-Box/quickevent/commit/27d9a76b)). Předání se tedy předpokládalo zkopírováním a vložením, například přes messenger.

Nastavení se ukládá do `QSettings` při zavření stránky, včetně hesla v čitelné podobě.

Stav spojení ukazuje LED vlevo nahoře: zelená připojeno, červená chyba přihlášení. Po odpojení se LED skryje (odkaz na neexistující ikonu), v chybovém pruhu se objeví "Diconnected from broker".

### 3.2 Startovka

Hlavní obrazovka po připojení. Načte všechny běhy aktuální etapy seřazené podle startovního času, případně omezené filtrem kategorií.

Každý závodník zabírá dvouřádkovou buňku:

```
+--+----------+---------------------------+-----------+----+
|  | 10:03:00 | Novák Jan                 | ABC1234   | tuž|
|  | 10:01:12 | H21                       | 8123456   | ka |
+--+----------+---------------------------+-----------+----+
 ^      ^                ^                      ^        ^
 |      |                |                      |        tlačítko úprav
 |      |                |                      registrace / číslo čipu
 |      |                jméno / kategorie
 |      startovní čas (bílý) / čas koridoru (žlutý)
 barevný proužek fáze koridoru
```

Barvy a stavy ([src/startlistitemdelegate.cpp](../src/startlistitemdelegate.cpp)):

| Prvek | Význam |
|---|---|
| černé pozadí, žlutý text | závodník zatím nezapsán v koridoru |
| tmavě zelené pozadí, bílý text | závodník má zapsaný čas koridoru |
| šedé pozadí, fialový rámeček | vybraný řádek (naposledy vyčtený čip nebo výsledek hledání) |
| žlutě podbarvené číslo čipu | čip, který je právě ve vyčítací stanici |
| proužek zelený | start za 2 až 3 minuty (fáze C3) |
| proužek oranžový | start za 1 až 2 minuty (fáze C2) |
| proužek červený | start do 1 minuty (fáze C1) |
| bez proužku | start za více než 3 minuty, nebo už odstartoval |

Fáze se počítají vůči aktuální minutě (sekundy se zaokrouhlí dolů) a překreslují se jednou za minutu. Barvy tedy odpovídají minutovým úsekům koridoru.

Startovní čas se zobrazuje buď jako čas dne (`hh:mm:ss`), nebo s volbou Relative start time jako minuty a sekundy od startu 00 (`mmm:ss`), jak bývá zvykem na českých startovkách.

Nahoře je navíc:

- hodiny s aktuálním časem telefonu,
- tlačítko se zaměřovačem ("sledovat teď"): startovka se sama posouvá tak, aby nahoře byl první závodník, jehož start ještě nenastal. Ruční posun prstem sledování vypne.
- tlačítko lupy: hledací panel.

Změny ze strany QuickEventu se promítají živě. Když někdo v QE změní závodníkovi čip nebo startovní čas, řádek se aktualizuje, smazaný závodník zmizí.

### 3.3 Zápis vstupu do koridoru klepnutím

Klepnutí do levé části řádku (oblast časů, šířka dvojnásobku výšky řádku) zapíše čas koridoru na aktuální čas. Chování ovlivňuje volba Toggle corridor time:

| Toggle corridor time | Klepnutí na řádek bez času | Klepnutí na řádek s časem |
|---|---|---|
| vypnuto (výchozí) | zapíše aktuální čas | nic se nestane |
| zapnuto | zapíše aktuální čas | smaže čas koridoru |

Výchozí chování tedy chrání před nechtěným smazáním, zapnutá volba umožňuje rychlou opravu omylem klepnutého závodníka.

### 3.4 Zápis vstupu do koridoru čipem

Když je k telefonu připojená vyčítací stanice SportIdent a závodník do ní vloží čip:

1. Zobrazí se číslo čipu v řádku SI reader nahoře.
2. Přehraje se zvuk "card inserted".
3. Aplikace najde první řádek startovky se stejným číslem čipu, zapíše mu čas koridoru, označí ho a posune na něj startovku.
4. Pokud čip ve startovce není, přehraje se zvuk "card not found" a nic se nezapíše.

Vyjmutí čipu se ignoruje. Na rozdíl od klepnutí se čip vždy zapíše znovu a přepíše dřívější čas koridoru.

Čip je tedy zároveň identifikace závodníka i kontrola, že běží se správným čipem. Závodník s jiným čipem, než má v QE, vyvolá "card not found" a startér ho musí dohledat ručně (hledáním) a čip opravit v detailu.

### 3.5 Kontrola včasnosti

Při každém zápisu času koridoru se kontroluje fáze. Pokud je závodník v koridoru více než 3 minuty před svým startem (fáze Early), přehraje se zvuk "corridor time error". Čas se přesto uloží.

Pozdní příchod (po startovním čase) se jako chyba nehlásí, fáze Started je přípustná. Pravděpodobný důvod: pozdní start je běžná situace, kterou startér řeší podle pravidel (start v náhradním čase) a zapsat ho potřebuje.

### 3.6 Detail závodníka

Ikona tužky vpravo v řádku otevře detail:

| Pole | Editovatelné |
|---|---|
| SI (číslo čipu) | ano |
| Corridor (čas koridoru) | jen tlačítky "nastavit teď" a "smazat" |
| Start | ne |
| Class, Competitor, Registration | ne |

Tlačítko zpět změny uloží a odešle do QE (jen skutečně změněné hodnoty). Tlačítko reload vrátí hodnoty z lokální startovky.

Tady startér řeší výměnu čipu (závodník si půjčil jiný) a opravy času koridoru.

### 3.7 Hledání

Lupa otevře hledací řádek. Od 3 znaků se hledá bez ohledu na velikost písmen ve jméně, registraci a čísle čipu. Nalezené řádky lze procházet šipkami, ukazatel `n/m` ukazuje pozici. Aktuální výsledek se označí a startovka se na něj posune.

### 3.8 Nepotvrzené změny

Menu, položka Unconfirmed changes, ukáže seznam změn, které aplikace odeslala, ale QuickEvent je zatím nepotvrdil zpětným signálem. Výpis je ve formátu CPON a lze ho zkopírovat.

Pravděpodobný smysl: startér na startu často nemá spolehlivé mobilní připojení. Seznam je důkaz, co se do QE nedostalo, a dá se v krajním případě předat ručně (například poslat zprávou do centra závodu).

### 3.9 Nastavení

Menu, položka Settings:

| Stránka | Obsah |
|---|---|
| UI | Toggle corridor time, Relative start time, výběr zvuku pro tři události (card inserted, card not found, corridor time error) s možností přehrát. Výchozí zvuky: `ding`, `look`, `buzz`. Lze zvolit None. |
| Stage | číslo aktuální etapy a čas startu 00, jen pro čtení (načteno z QE) |
| Filter | zapnutí filtru a výběr kategorií, rychlá tlačítka H (všechny mužské), D (všechny ženské), Clear, Invert. Tlačítka jsou v kódu schovaná (`buttonBar->hide()`). |
| Serial port | desktop: zapnutí čtečky, výběr portu, test vyčítání s logem; Android: jen pokyn "připojte stanici přes USB OTG a restartujte aplikaci" |

Po zavření nastavení se startovka znovu načte z QE.

Filtr kategorií pravděpodobně slouží pro závody s více starty: každý startér vidí jen kategorie svého startu.

### 3.10 Vyčtení čipu technicky

- Podporované stanice: vyčítací stanice SportIdent s USB převodníkem CP210x. Na Androidu se hledá konkrétně USB identifikátor `10c4:800a`, který SportIdent používá.
- Komunikace 38400 Bd, 8N1. Stanice musí být v režimu, kdy posílá zprávy o vložení čipu v rozšířeném protokolu (příkazy `0xE5`, `0xE6`, `0xE8`, vyjmutí `0xE7`). Aplikace stanici nijak nekonfiguruje a nečte obsah čipu, zajímá ji jen číslo.
- Číslo čipu: SI5 se skládá ze série a čísla (`série * 100000 + číslo`), SI6/8/9/10/11/SIAC ze 3 bajtů. Poslední upstream commit "Some cards IDs are not read correctly" upravil právě tento výpočet.
- CRC se nekontroluje a předpokládá se, že celá zpráva přijde v jednom bloku dat.
- Na Androidu se čtečka inicializuje jen při spuštění aplikace. Při prvním připojení Android požádá o oprávnění k USB zařízení a aplikaci je pak potřeba spustit znovu.

Referenční implementace protokolu: [Quick-Box/siutils](https://github.com/Quick-Box/siutils) (C++, stejný autor) a [GecoSI](https://github.com/sdenier/GecoSI) (Java).

### 3.11 Parametry příkazové řádky

Aplikace přijímá standardní volby libshv klienta (`-s/--server-host`, `-u/--user`, `--password`, `--login-type`, `--rpc-reconnect-interval` s výchozí hodnotou 10 s, logovací volby necrologu, například `-v`) a navíc `--fake-stage-start-time`. Ta nastaví start etapy na aktuální čas minus 5 minut, aby šlo vyvíjet a testovat barvy koridoru mimo den závodu. Hodnota `--server-host` se předvyplní do přihlašovací stránky. Použití je hlavně pro desktopovou variantu, na Androidu se parametry běžně nepředávají.

## 4. Filosofie a pravděpodobné záměry autora

Následující body jsou odvozené z kódu a historie, autor je výslovně nepopisuje.

1. **Jednoúčelový nástroj pro jednu roli.** Aplikace neumí nic jiného než startovku a koridor. Nemá vlastní databázi, přihlášky ani výsledky. Vše ostatní zůstává v QuickEventu.

2. **QuickEvent je jediný zdroj pravdy.** Startertool jen zobrazuje data z QE a posílá do něj změny. Lokální zápis se sice ukáže hned, ale za potvrzený se považuje až po signálu z QE. Při každém novém připojení se startovka načítá celá znovu.

3. **Živá obousměrná synchronizace přes internet.** Volba SHV brokeru znamená, že start a centrum závodu nemusí být ve stejné síti. Oba se připojují ven k brokeru (výchozí veřejný demo broker Elektroline). Změny se nešíří dotazováním, ale signály. Autor QuickEventu i startertoolu (František Vacek) je zároveň nejaktivnějším přispěvatelem knihovny libshv. Volba technologie tedy pravděpodobně vycházela z toho, co znal a měl k dispozici.

4. **Ovládání jednou rukou venku.** Velká tlačítka (commit "Bigger buttons"), dvouřádkové řádky, klepnutí rozdělené na zóny místo malých ovládacích prvků, vlastní rolování tažením, tmavé téma. Zvuková upozornění umožňují sledovat závodníky místo displeje: zvuk potvrdí vložený čip, jiný zvuk upozorní na neznámý čip nebo předčasný příchod.

5. **Čip jako nejrychlejší vstup.** Nejrychlejší průchod je, když závodník sám vloží čip do stanice u startéra. Startér jen poslouchá zvuky a zasahuje při chybě. Klepnutí je záloha pro závodníky bez čipu v QE nebo při výpadku stanice.

6. **Tolerance k chybám místo blokování.** Předčasný příchod se ohlásí, ale zapíše. Neznámý čip se ohlásí, ale nic se nezablokuje. Rozhodnutí nechává aplikace na startérovi.

7. **Experimentální a nedokončený prototyp.** Sloupec `corridorTime` je v QE označený jako experimentální, SHV API v QE mělo v dokumentaci poznámku DRAFT, vývoj trval necelé tři měsíce (duben až červenec 2024) a krátce po vydání verze 0.2.0 skončil. V README zůstaly neodškrtnuté body "published on Google Play" a "public SHV broker for event organizers".

8. **Český kontext.** Výchozí broker je český, rychlé filtry H/D odpovídají českému značení kategorií, relativní startovní čas odpovídá českým startovkám.

## 5. Vývoj a současný stav ekosystému

| Datum | Událost |
|---|---|
| 02/2024 | QuickEvent: kostra služby SHV API ([Quick-Box/quickevent](https://github.com/Quick-Box/quickevent)) |
| 21. 4. 2024 | startertool: první commit |
| 05/2024 | startovka, filtr kategorií, živé změny z QE, detail běhu, vyčítání čipů na desktopu, koridory, hledání, zvuky, nepotvrzené změny |
| 06/2024 | dotykové ovládání, Android a USB OTG čtečka, event path a API klíč, tmavé téma, mdBook dokumentace |
| 4. 7. 2024 | verze 0.2.0 |
| 13. 7. 2024 | poslední commit, relativní startovní čas a oprava čísel čipů |
| 2. 11. 2024 | QuickEvent: odstranění SHV API, náhrada službou QX ([commit 0e4dbac2](https://github.com/Quick-Box/quickevent/commit/0e4dbac2)) |
| 10/2025 | [Quick-Box/qxhttpd](https://github.com/Quick-Box/qxhttpd) (výměnný HTTP server pro QX) archivován ve prospěch [OFeed](https://github.com/orienteerfeed/ofeed) |
| 2026 | QuickEvent 3.6.x plní `runs.corridorTime` ze změn OFeed s původem START |

Důsledek: **startertool se v současné podobě s aktuálním QuickEventem nespojí**, protože protistrana (SHV API) už neexistuje. Aplikace se spustí a zobrazí přihlášení, ale startovku nenačte.

Funkčně podobné směry u téhož autora (neověřeno, zda pokrývají koridor): [fvacek/qxeventd](https://github.com/fvacek/qxeventd) (Rust, aplikační server), [fvacek/qxeventweb](https://github.com/fvacek/qxeventweb) (webový klient QE), [fvacek/qxdroid](https://github.com/fvacek/qxdroid) (Android klient pro vyčítání SI, na Google Play).

## 6. Zjištěné nedostatky

Seřazeno podle dopadu na provoz na závodě.

| Nedostatek | Místo | Dopad |
|---|---|---|
| Protistrana SHV API v QE neexistuje | QuickEvent od 11/2024 | aplikace nemá s čím komunikovat |
| Při novém připojení se smažou nepotvrzené změny (`setResult` vyčistí seznam a startovku přepíše daty z QE). Klient se po výpadku sám připojuje znovu každých 10 s, takže k tomu dojde automaticky. | [src/startlistmodel.cpp](../src/startlistmodel.cpp) `setResult`, [src/startlistwidget.cpp](../src/startlistwidget.cpp) `reload` | zápisy provedené bez spojení se po obnovení spojení tiše ztratí |
| Změna provedená bez spojení se neodešle ani později, chyba se nezobrazí | [src/application.cpp](../src/application.cpp) `callShvMethod` | startér si myslí, že je zapsáno |
| Nový závodník přidaný v QE se do startovky nevloží (`RpcSqlResult::setValue` mimo rozsah nic nedělá, model přitom ohlásí vložení řádku) | `applyRemoteRecordChanges` | chybějící řádek, možná nekonzistence modelu |
| `setRecord` v QE fungoval jen při otevřeném modulu Runs a kontrola API klíče byla neúčinná | QE `RunsPlugin::setRunsRecord`, `ShvClientService` | ztráta zápisů, bezpečnost |
| Čtečka na Androidu se inicializuje jen při spuštění, po udělení oprávnění nutný restart | [src/mainwindow.cpp](../src/mainwindow.cpp) `initCardReader` | zdržení na startu |
| SI zpráva se nesestavuje z více bloků, nekontroluje se CRC | [src/si.cpp](../src/si.cpp) | občasné "ETX not received", teoreticky špatné číslo |
| Stav koridoru závisí na hodinách telefonu, není synchronizace času | `Application` časovač | posun barev koridoru a zapsaných časů |
| Filtr kategorií skládá SQL podmínku z názvů bez escapování | [src/startlistwidget.cpp](../src/startlistwidget.cpp) `reload` | kategorie s apostrofem rozbije dotaz |
| Heslo uložené v čitelné podobě v `QSettings` | [src/logindialogwidget.cpp](../src/logindialogwidget.cpp) | nízký |
| Odkaz na neexistující `gray-led.svg` | [src/mainwindow.cpp](../src/mainwindow.cpp) | po odpojení chybí LED |
| Zbytečná oprávnění (kamera, mikrofon, Bluetooth, zápis na úložiště) | automaticky z Qt modulů | nedůvěra uživatelů, problém pro Google Play |
| Žádné testy, žádné překlady | celý projekt | |

## 7. Vztah k záměru v ROB

[ZAMER.md](../../ZAMER.md) počítá se startertoolem jako inspirací pro tok dat ze startu na shromaždiště. Z analýzy plyne:

- Myšlenka i UI (startovka s fázemi koridoru, zápis čipem nebo klepnutím, zvuky, nepotvrzené změny) odpovídají zjednodušené variantě v záměru, kde kontrolu v prvním koridoru dělá telefon se čtečkou.
- Transportní vrstva (SHV přes internet, bez fronty a bez dosílání) záměru neodpovídá. Záměr vyžaduje offline provoz, pořadová čísla, potvrzení a dosílání po výpadku, tedy přesně to, co v kapitole 6 chybí.
- Protistranu v QuickEventu by bylo potřeba vytvořit znovu (vlastní služba, OFeed, nebo nový protokol).
