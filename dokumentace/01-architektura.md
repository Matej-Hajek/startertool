# Startertool: architektura

Dokument popisuje technickou stavbu aplikace QuickEvent starter tool (dále startertool): jazyky, rozložení kódu, závislosti, frameworky, sestavení a běhové toky. Co aplikace dělá z pohledu uživatele, popisuje [02-funkce.md](02-funkce.md).

Stav k 17. 9. 2026, větev `update-qt6.11` forku [Matej-Hajek/startertool](https://github.com/Matej-Hajek/startertool). Původní repozitář [Quick-Box/startertool](https://github.com/Quick-Box/startertool) je archivovaný.

## 1. Přehled

| Vlastnost | Hodnota |
|---|---|
| Typ | Nativní GUI aplikace (Qt Widgets), primárně pro Android, sestavitelná i pro desktop |
| Hlavní jazyk | C++20 |
| Další jazyky | Java (USB sériový port na Androidu), Qt Designer XML (`.ui`), Qt stylesheet (`.css`), CMake |
| Framework | Qt 6 (Widgets, Gui, Svg, SerialPort, Network, Multimedia) |
| Komunikace | SHV RPC (Silicon Heaven) přes knihovnu libshv, klient se připojuje k SHV brokeru |
| Hardware | SportIdent vyčítací stanice přes USB (Android: USB OTG, desktop: sériový port) |
| Licence | MIT ([LICENSE](../LICENSE)) |
| Autor | František Vacek, vývoj duben až červenec 2024, 61 commitů |
| Velikost | cca 4 800 řádků vlastního kódu (C++, Java, `.ui`, CSS) |
| Verze | 0.2.0 upstream, 0.3.0 ve forku ([src/version.h](../src/version.h)) |
| Testy, CI | Žádné testy. Jediný workflow sestavuje mdBook dokumentaci ([.github/workflows/mdbook.yml](../.github/workflows/mdbook.yml)) |

## 2. Rozložení repozitáře

```
startertool/
  CMakeLists.txt          sestavení, seznam zdrojů, Android vlastnosti
  startertool.qrc         Qt resource soubor (ikony, styly, zvuky)
  src/                    veškerý C++ kód a .ui formuláře (plochá struktura)
  android/                Android šablona: manifest, Gradle, Java kód, ikony
  images/                 SVG ikony (+ PNG ikona aplikace)
  sound/                  WAV zvuky pro upozornění
  style/                  Qt stylesheety (světlý a tmavý)
  doc/                    mdBook dokumentace (jen úvod a privacy policy)
  3rdparty/               git submoduly: libshv, necrolog, quickbox
  dokumentace/            tato dokumentace
```

Kód nemá vnitřní adresářovou strukturu ani jmenné prostory (kromě `si`). Rozdělení na vrstvy je dané jen názvy tříd.

## 3. Vrstvy a třídy

### 3.1 Start a aplikace

| Soubor | Třída | Úloha |
|---|---|---|
| [src/main.cpp](../src/main.cpp) | `main()` | Nastaví jméno a verzi aplikace, zpracuje parametry příkazové řádky (necrolog + `AppCliOptions`), na Androidu přesměruje log do logcatu (tag `startertool`), vytvoří `Application` a `MainWindow`. |
| [src/appclioptions.h](../src/appclioptions.h), [.cpp](../src/appclioptions.cpp) | `AppCliOptions` | Rozšíření `shv::iotqt::rpc::ClientAppCliOptions` o volbu `--fake-stage-start-time` (vývojová: start etapy = teď minus 5 minut). |
| [src/application.h](../src/application.h), [.cpp](../src/application.cpp) | `Application` (`QApplication`) | Centrální objekt: drží SHV spojení, konfiguraci etapy, aktuální čas, naposledy vložený čip, přehrává zvuky, načítá stylesheet. Slouží jako sběrnice signálů mezi částmi aplikace. |
| [src/version.h](../src/version.h) | | Makro `APP_VERSION`. |

`Application` je fakticky globální singleton (`Application::instance()`), přes který spolu komunikují ostatní třídy. Neexistuje oddělená servisní vrstva ani dependency injection.

Důležité signály `Application`:

| Signál | Kdo ho vysílá | Kdo poslouchá |
|---|---|---|
| `brokerConnectedChanged(bool, QString)` | stav SHV spojení | `MainWindow` (LED, chybový pruh), `StartListWidget` (reload), `LoginDialogWidget` (zavření) |
| `runChanged(int, QVariant)` | příchozí SHV signál `runchng` | `StartListModel::applyRemoteRecordChanges` |
| `currentTimeChanged(QDateTime)` | časovač 100 ms, jednou za sekundu | hodiny v liště, `StartListModel` (překreslení koridorů), automatické rolování |
| `cardInsertedChanged(unsigned)` | `setCardInserted()` po vyčtení čipu | `StartListWidget::onCardInserted` |
| `settingsChanged()` | zavření nastavení | `StartListWidget` (reload) |
| `showErrorRq(QString, level)` | kdokoli | `MainWindow::showError` |
| `androidSerialDataArrived`, `androidSerialExceptionArrived` | JNI callbacky | `SerialPort` (Android) |

### 3.2 Uživatelské rozhraní

Hlavní okno obsahuje horní lištu a `QStackedWidget`. Všechny "dialogy" jsou ve skutečnosti widgety vložené do stacku přes `MainWindow::showDialogWidget()`, po dobu jejich zobrazení je lišta zakázaná a po zničení widgetu se znovu povolí. Jde o navigaci vhodnou pro telefon (celoobrazovkové stránky místo oken).

| Soubor | Třída | Úloha |
|---|---|---|
| [src/mainwindow.h](../src/mainwindow.h), [.cpp](../src/mainwindow.cpp), [.ui](../src/mainwindow.ui) | `MainWindow` | Lišta (LED spojení, hodiny, tlačítko "sledovat aktuální čas", hledání, menu), řádek s posledním vyčteným čipem, hledací panel, chybový pruh, stack stránek. Inicializuje čtečku čipů. |
| [src/startlistwidget.h](../src/startlistwidget.h), [.cpp](../src/startlistwidget.cpp), [.ui](../src/startlistwidget.ui) | `StartListWidget` | Stránka startovky. Načítá data z QE, reaguje na vložený čip, na klepnutí do řádku, rolování na aktuální čas. |
| [src/startlisttableview.h](../src/startlisttableview.h), [.cpp](../src/startlisttableview.cpp) | `StartListTableView` (`QTableView`) | Vlastní obsluha dotyku: tažení prstem roluje, klepnutí se podle pozice v řádku převede na "zapsat čas koridoru" (levá část) nebo "upravit" (tužka vpravo). |
| [src/startlistitemdelegate.h](../src/startlistitemdelegate.h), [.cpp](../src/startlistitemdelegate.cpp) | `StartListItemDelegate` | Ruční vykreslení dvouřádkové buňky: barevný proužek koridoru, startovní čas, čas koridoru, jméno, kategorie, registrace, číslo čipu, ikona tužky. |
| [src/runwidget.h](../src/runwidget.h), [.cpp](../src/runwidget.cpp), [.ui](../src/runwidget.ui) | `RunWidget` | Detail závodníka: editace čísla čipu a času koridoru, uložení při odchodu. |
| [src/logindialogwidget.h](../src/logindialogwidget.h), [.cpp](../src/logindialogwidget.cpp), [.ui](../src/logindialogwidget.ui) | `LoginDialogWidget` | Přihlášení k SHV brokeru, rozklad URL na části, automatické připojení. |
| [src/unconfirmedchangesdialogwidget.h](../src/unconfirmedchangesdialogwidget.h), [.cpp](../src/unconfirmedchangesdialogwidget.cpp), [.ui](../src/unconfirmedchangesdialogwidget.ui) | `UnconfirmedChangesDialogWidget` | Textový výpis lokálních změn, které QE zatím nepotvrdil (formát CPON), s tlačítkem kopírovat. |
| [src/settingsdialogwidget.h](../src/settingsdialogwidget.h), [.cpp](../src/settingsdialogwidget.cpp), [.ui](../src/settingsdialogwidget.ui) | `SettingsDialogWidget` | Kontejner stránek nastavení (tlačítka vlevo, stránky vpravo), `load()` při přepnutí na stránku, `save()` při odchodu. |
| [src/settingspage.h](../src/settingspage.h), [.cpp](../src/settingspage.cpp) | `SettingsPage` | Abstraktní předek stránky nastavení (`load`, `save`, `caption`). |
| [src/uisettingspage.*](../src/uisettingspage.cpp) | `UiSettingsPage` | Chování klepnutí, relativní start, výběr zvuků. |
| [src/stagesettingspage.*](../src/stagesettingspage.cpp) | `StageSettingsPage` | Jen zobrazení čísla etapy a času startu (načteno z QE, needitovatelné, `save()` je prázdné). |
| [src/classfiltersettingspage.*](../src/classfiltersettingspage.cpp) | `ClassFilterSettingsPage` | Filtr kategorií, seznam kategorií se načítá z QE. |
| [src/serialportsettingspage.*](../src/serialportsettingspage.cpp) | `SerialPortSettingsPage` | Desktop: výběr sériového portu, test čtení čipů. |
| [src/androidserialportsettingspage.*](../src/androidserialportsettingspage.cpp) | `AndroidSerialPortSettingsPage` | Android: jen informační text (připojit stanici přes OTG a restartovat aplikaci). |

### 3.3 Datový model

| Soubor | Třída | Úloha |
|---|---|---|
| [src/rpcsqlresultmodel.h](../src/rpcsqlresultmodel.h), [.cpp](../src/rpcsqlresultmodel.cpp) | `RpcSqlResultModel` (`QAbstractTableModel`) | Obecný model nad `shv::coreqt::data::RpcSqlResult` (tabulka ve formě polí a řádků, jak ji vrací QE). |
| [src/startlistmodel.h](../src/startlistmodel.h), [.cpp](../src/startlistmodel.cpp) | `StartListModel` | Startovka jako jeden sloupec s rolemi. Mapuje role na SQL sloupce z QE, dopočítává absolutní čas startu a fázi koridoru, provádí lokální změny, drží seznam nepotvrzených změn, aplikuje vzdálené změny, fulltextové hledání. |

Role modelu a jejich zdroj ([src/startlistmodel.cpp](../src/startlistmodel.cpp), funkce `roleToName`):

| Role | Sloupec z QE | Poznámka |
|---|---|---|
| `RunId` | `runs.id` | identifikátor běhu v etapě |
| `CompetitorName` | `competitorname` | v QE složeno jako `příjmení jméno` |
| `Registration` | `competitors.registration` | registrace (např. ČSOS) |
| `ClassName` | `classes.name` | kategorie |
| `StartTime` | `runs.starttimems` | ms od startu etapy (start 00) |
| `SiId` | `runs.siid` | číslo čipu |
| `CorridorTime` | `runs.corridortime` | čas vstupu do koridoru, jediný typovaný sloupec (`QDateTime`) |
| `StartDateTime` | počítaná | start etapy z QE + `StartTime` |
| `Corridor` | počítaná | fáze koridoru `CEarly`, `C3`, `C2`, `C1`, `CStarted` |
| `IsSelectedRow` | počítaná | zvýrazněný řádek (vyčtený nebo nalezený) |

Názvy sloupců jsou v kódu malými písmeny s komentářem "because of SQL", model tedy závisí na tom, jak databáze QE (SQLite, PostgreSQL) vrací jména sloupců.

### 3.4 Čtečka čipů

| Soubor | Třída | Úloha |
|---|---|---|
| [src/si.h](../src/si.h), [.cpp](../src/si.cpp) | `si::parseDetectMessageData` | Parser jedné zprávy SportIdent rozšířeného protokolu: kontrola STX/ETX, rozpoznání příkazů `0xE5` (SI5 vložen), `0xE6` (SI6), `0xE8` (SI8/9/10/11/SIAC), `0xE7` (čip vyjmut), výpočet čísla čipu. CRC se nekontroluje. |
| [src/serialport.h](../src/serialport.h), [.cpp](../src/serialport.cpp) | `SerialPort` | Dvě implementace se stejným rozhraním (`open`, `close`, `read`, signál `readyRead`), volba podle `#ifdef ANDROID`. Desktop: `QSerialPort`, 38400 Bd 8N1. Android: obal nad Java třídou přes JNI. |
| [android/src/org/quickbox/startertool/SerialPort.java](../android/src/org/quickbox/startertool/SerialPort.java) | `SerialPort` (Java) | Najde USB zařízení, požádá o oprávnění, otevře port přes knihovnu usb-serial-for-android (38400 8N1), data posílá do C++ přes nativní metody `nativeDeviceNewData` a `nativeDeviceException`. Statická `findSerialPort()` hledá VID/PID `10c4:800a` (SportIdent). |
| [android/src/org/quickbox/startertool/CustomProber.java](../android/src/org/quickbox/startertool/CustomProber.java) | `CustomProber` | Přiřadí SportIdent `10c4:800a` ovladač CP21xx. |
| [android/res/xml/device_filter.xml](../android/res/xml/device_filter.xml) | | Seznam USB zařízení, při jejichž připojení Android nabídne spuštění aplikace (převzato z příkladu usb-serial-for-android, doplněn SportIdent). |

Poznámky k SI parseru jsou v [02-funkce.md](02-funkce.md), část Vyčtení čipu.

### 3.5 Zdroje

[startertool.qrc](../startertool.qrc) vkládá do binárky:

- `images/*.svg`: ikony tlačítek, LED stavu spojení, tužka, ikona aplikace. Soubor `ok.svg` se nepoužívá. Kód odkazuje na `gray-led.svg`, který neexistuje (správně by byl `off-led.svg`), LED po odpojení tedy zmizí.
- `style/style.css`, `style/style-dark.css`: minimální stylesheety (velikost ikon, barva tlačítek). Načítá se vždy tmavý ([src/application.cpp](../src/application.cpp), `loadStyle`), přepínání podle systému je zakomentované.
- `sound/*.wav`: `ding`, `dingding`, `buzz`, `look`.

Překlady nejsou. `LinguistTools` se sice hledá v CMake, ale žádné `.ts` soubory neexistují, texty jsou anglicky.

## 4. Závislosti

### 4.1 Frameworky a knihovny

| Závislost | Verze ve forku | Způsob | Použití |
|---|---|---|---|
| [Qt 6](https://doc.qt.io/qt-6/) | 6.11.2 | systémová instalace (aqtinstall) | Widgets, Gui, Svg (ikony, tužka), SerialPort (desktop), Network (SHV přes TCP/SSL), Multimedia (zvuky) |
| [libshv](https://github.com/silicon-heaven/libshv) | master `75bea642` | submodul `3rdparty/libshv` | SHV RPC klient (`shv::iotqt::rpc::ClientConnection`, `RpcCall`), ChainPack/CPON, `RpcSqlResult`, konverze `QVariant` a `RpcValue`, CLI volby, logovací makra `shvInfo()` apod. Sestavují se komponenty `libshvchainpack-c`, `libshvchainpack-cpp`, `libshvcore`, `libshvcoreqt`, `libshviotqt`. Broker, visu a websockety jsou vypnuté. |
| [necrolog](https://github.com/fvacek/necrolog) | master `3d394c3` | submodul `3rdparty/necrolog` | Logování, úrovně logu, parsování logovacích voleb příkazové řádky. |
| [usb-serial-for-android](https://github.com/mik3y/usb-serial-for-android) | 3.11.0 | Gradle z JitPack | USB sériové ovladače na Androidu (CP21xx, FTDI, CDC ...). |
| AndroidX Core | 1.17.0 | Gradle | `FileProvider` z Qt šablony. |
| quickbox | `f68f887` | submodul `3rdparty/quickbox` | Nepoužívá se, CMake ho nezahrnuje. Pozůstatek raného vývoje (siutils byly odstraněny commitem "Remove submodule siutils"). |

### 4.2 Silicon Heaven (SHV)

SHV je RPC protokol a ekosystém od firmy Elektroline. Klienti a zařízení se připojují k brokeru, který tvoří strom cest (podobně jako souborový systém). Na cestách jsou uzly s metodami a signály. Zprávy se kódují binárně (ChainPack) nebo textově (CPON, JSON podobný zápis).

- dokumentace protokolu: <https://silicon-heaven.github.io/shv-doc/>
- knihovna: <https://github.com/silicon-heaven/libshv>
- výchozí broker v aplikaci: `tcp://nirvana.elektroline.cz:3756` (veřejný demo broker Elektroline)

libshv podporuje schémata URL `tcp`, `ssl`, `ws`, `wss`, `serial`, `unix` a `unixs`. Ve forku jsou websockety vypnuté (`LIBSHV_WITH_WEBSOCKETS OFF`). Na Androidu se nebalí OpenSSL (log hlásí "Couldn't load ssl library"), `ssl://` tam tedy nejspíš nefunguje.

## 5. Sestavení

### 5.1 CMake

[CMakeLists.txt](../CMakeLists.txt):

1. Nastaví C++20, AUTOMOC, AUTOUIC, AUTORCC.
2. Vypne nepotřebné části libshv (broker, visu, websockety, testy, utility, předkompilované hlavičky).
3. Najde Qt6 komponenty.
4. `add_subdirectory` pro necrolog a libshv.
5. `qt_add_executable(startertool ...)` se všemi zdroji včetně Java souborů (kvůli zobrazení v IDE a nasazení).
6. Linkuje `Qt::Widgets Qt::Svg Qt::Multimedia libshviotqt`.
7. Android vlastnosti: `QT_ANDROID_PACKAGE_SOURCE_DIR=android`, cílové SDK 36, version code 3, version name z `PROJECT_VERSION`.

Knihovny libshv a necrolog se sestavují jako sdílené (`.so`) a `androiddeployqt` je přibalí do APK.

### 5.2 Android

- Šablona v [android/](../android/) je převzatá z Qt 6.11.2 a doplněná o USB filtr, ikonu a závislost usb-serial-for-android.
- Gradle 9.3.1, Android Gradle Plugin 9.0.0, Java 17, compile a target SDK 36, minSdk 28 (výchozí Qt 6.11).
- Balíček `org.quickbox.startertool`, aktivita `org.qtproject.qt.android.bindings.QtActivity`.
- Oprávnění doplňuje Qt automaticky podle modulů: `INTERNET`, `ACCESS_NETWORK_STATE`, `CAMERA`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS` (Multimedia), `BLUETOOTH`, `WRITE_EXTERNAL_STORAGE`. Aplikace reálně potřebuje jen síť a USB.
- ABI se volí podle Qt kitu. Telefon Samsung Galaxy A13 (SM-A135F) má 32bitový userspace, proto `android_armv7` (armeabi-v7a).

Postup sestavení a instalace (ověřeno 17. 9. 2026):

```sh
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
~/Qt/6.11.2/android_armv7/bin/qt-cmake -S . -B build-android -G Ninja \
  -DCMAKE_MAKE_PROGRAM=$HOME/Android/Sdk/cmake/3.22.1/bin/ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DANDROID_SDK_ROOT=$HOME/Android/Sdk \
  -DANDROID_NDK_ROOT=$HOME/Android/Sdk/ndk/28.2.13676358 \
  -DQT_HOST_PATH=$HOME/Qt/6.11.2/gcc_64
cmake --build build-android -j16

# podepsání debug klíčem a instalace
BT=$HOME/Android/Sdk/build-tools/36.1.0
$BT/zipalign -f -p 4 build-android/android-build/startertool.apk build-android/aligned.apk
$BT/apksigner sign --ks ~/.android/debug.keystore --ks-pass pass:android \
  --out build-android/startertool.apk build-android/aligned.apk
adb install -r build-android/startertool.apk
```

Známé nástrahy:

- Nepředávat `-DQT_ANDROID_SDK_BUILD_TOOLS_REVISION`. Makro v Qt 6.11.2 pak vrátí prázdnou hodnotu a Gradle skončí chybou "Invalid revision".
- `qt-cmake` z aqtinstall nemá příznak spustitelnosti (`chmod +x`).
- AGP 9 ve výchozím stavu negeneruje `BuildConfig`, Java kód na něj proto neodkazuje.

### 5.3 Desktop

Stejný CMake s desktopovým Qt kitem (`~/Qt/6.11.2/gcc_64`). Čtečka se pak konfiguruje v nastavení (Serial port) a používá `QSerialPort`. Desktopová varianta se ve forku zatím nesestavovala.

### 5.4 Úpravy ve forku oproti upstreamu

Commit `80805dc`:

- libshv a necrolog aktualizované na aktuální master (stará libshv se nezkompiluje s libc++ z NDK r28),
- přizpůsobení API: cesta `necrolog/necrologlevel.h`, konstruktor `ClientConnection` vyžaduje user agent,
- nová Android šablona (viz 5.2), usb-serial-for-android 3.11.0,
- submoduly přes HTTPS místo SSH,
- verze 0.3.0.

## 6. Běhové toky

### 6.1 Start aplikace

```
main()
  NecroLog::setCLIOptions, AppCliOptions::parse, loadConfigFile
  Application(...)            stylesheet, časovač 100 ms
  MainWindow()
    StartListWidget -> stack
    menu: Connection, Unconfirmed changes, Settings
    LoginDialogWidget(autoconnect) -> stack
    initCardReader()
```

### 6.2 Připojení a načtení startovky

```
LoginDialogWidget::connectToBroker
  Application::connectToBroker(url)
    path z URL = eventShvPath, query api_key = shvApiKey
    ClientConnection("startertool").setConnectionUrl(url).open()
  -> brokerConnectedChanged(true)
       subscribeChanges()              odběr signálu runchng se source "record"
       loadCurrentStageConfig()        <eventPath>/event/currentStage/config : get
       LoginDialogWidget se zavře
       StartListWidget::reload()       <eventPath>/event/currentStage/runs : table
                                        {orderBy: "runs.startTimeMs", where: "classes.name IN (...)"}
```

Každé volání nese v `userId` mapu `{apiKey: "<klíč>"}`, kterou QE kontroloval.

### 6.3 Zápis změny (lokální -> QE)

```
klepnutí / vložení čipu / RunWidget::save
  StartListModel::updateLocalRecord(run_id, {role: hodnota})
    zapíše hodnotu do modelu (okamžitě vidět)
    porovná starou a novou hodnotu, rozdíly -> chngmap
    u CorridorTime kontrola fáze koridoru -> případně corridorTimeCheckError (zvuk)
    m_unconfirmedRecordChanges[run_id] += chngmap
    localRecordUpdated(run_id, chngmap)
  Application::updateRun
    <eventPath>/event/currentStage/runs : setRecord [run_id, chngmap]
```

### 6.4 Příjem změny (QE -> lokální)

```
SHV signál runchng, source "record", params [run_id, record]
  Application::onRpcMessageReceived -> runChanged
  StartListModel::applyRemoteRecordChanges
    record null        -> řádek se odstraní
    řádek existuje     -> hodnoty se přepíšou, klíče se odeberou z nepotvrzených změn
    řádek neexistuje   -> pokus o vložení nového řádku
```

Potvrzení zápisu tedy není odpověď na `setRecord`, ale až signál `runchng`, který QE vyšle po uložení do databáze. Tím se změna odebere ze seznamu nepotvrzených.

### 6.5 Vyčtení čipu

```
Android: USB -> SerialInputOutputManager (Java vlákno) -> nativeDeviceNewData
         -> Application::androidSerialDataArrived -> SerialPort::onNewDataArrived -> readyRead
Desktop: QSerialPort::readyRead -> SerialPort::readyRead

MainWindow (lambda na readyRead)
  si::parseDetectMessageData -> (siid, cmd)
  cmd != vyjmutí -> Application::setCardInserted(siid)
    zvuk "card inserted"
    cardInsertedChanged -> StartListWidget::onCardInserted
      najde řádek se stejným siid -> updateLocalRecord(CorridorTime = teď), zvýraznění
      nenajde -> zvuk "card not found"
```

## 7. Serverová strana (QuickEvent SHV API)

Startertool nemá vlastní úložiště dat. Protistranou byla služba `ShvApi` v QuickEventu, přidaná v únoru až červenci 2024 a odstraněná commitem [0e4dbac2 "Remove SHV API"](https://github.com/Quick-Box/quickevent/commit/0e4dbac2) z 2. 11. 2024. Kód služby je dostupný v rodičovském commitu [95bef2d6](https://github.com/Quick-Box/quickevent/tree/95bef2d6cf1fe9e8ad8c1f9bb404b3b5473a19c3/quickevent/app/quickevent/plugins/Event/src/services/shvapi).

QE se k brokeru připojoval jako zařízení (`DeviceConnection`) s mount pointem `eventPath` (výchozí `test/qe/<název závodu>-<importId>`) a vystavoval strom:

```
<eventPath>/
  .app                          ping, name ("QuickEvent")
  sql                           obecný SQL uzel
  event                         name, currentStage, eventConfig
    currentStage/
      config                    get -> data etapy (id, startDateTime, ...)
      runs                      table {where, orderBy}, record(id), setRecord([id, map])
                                signál runchng [id, změněné hodnoty], source "record"
      classes                   table
```

Chování důležité pro startertool:

- `runs.table` vrací výsledek dotazu `RunsPlugin::runsQuery` pro aktuální etapu (runs.*, classes.name, competitors.registration, `competitorName` a další).
- `runs.setRecord` zapisuje přes `RunsTableModel` otevřený v GUI QE (`RunsPlugin::setRunsRecord`). Pokud modul Runs v QE nebyl otevřený, zápis se neprovedl. Mazání a vkládání řádků hlásí "not implemented yet".
- `runchng` se vysílá při databázové události `DBEVENT_RUN_CHANGED`. Tu QE vyvolával při uložení řádku v tabulce běhů, při přiřazení vyčteného čipu (CardReader) a při úpravě, přidání nebo smazání závodníka (Competitors, smazání posílá prázdný záznam). Startertool se tak dozví i o změnách provedených přímo v QE.
- Kontrola API klíče byla v `ShvClientService::onRpcMessageReceived` neúčinná: `handleRpcRequest` se volal ještě před kontrolou klíče.

V aktuálním QuickEventu (3.6.10) SHV API není. Sloupec `runs.corridorTime` v databázi zůstal (komentář "Experimental") a dnes ho plní integrace s [OFeed](https://github.com/orienteerfeed/ofeed): změny s původem `START` nastaví `corridorTime` (`OFeedClient::processCorridorTimeUpdate`). Startertool v současné podobě se tedy s aktuálním QE nespojí.
