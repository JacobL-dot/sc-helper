# SC Helper

[English](README.md) · **Česky**

Pomocník pro **Star Citizen** ve Windows. Přečte z obrazovky sken kamene a řekne ti, kolik kámen stojí,
jestli ho tvůj laser rozbije a kde ho prodat. Má i ceny komodit, obchodní trasy, salvage, DPS kalkulačku,
plánovač rafinerie, dělení výdělku v posádce a deník výdělku.

<p align="center"><img src="docs/img/cs/home.webp" width="760" alt="Rozcestník SC Helperu se sedmi nástroji"></p>

**[⬇ Stáhnout nejnovější verzi](https://github.com/JacobL-dot/sc-helper/releases/latest)** · zdarma ·
Windows 10 / 11 · jeden soubor, bez instalace

> SC Helper je neoficiální fanouškovský nástroj. Jen čte obrazovku. Nečte paměť hry, nemačká klávesy
> a ve hře nic nemění.

---

## Obsah

- [Instalace a první spuštění](#instalace-a-první-spuštění)
- [Okno programu](#okno-programu)
- [Těžba](#těžba)
  - [Sken kamene](#sken-kamene) · [Radar](#radar) · [Náklad lodi](#náklad-lodi) · [Zvládne to laser?](#zvládne-to-laser) · [Kam s tím](#kam-s-tím) · [Mini proužek](#mini-proužek)
  - [Záložka Obchod](#záložka-obchod) · [Záložka Rafinerie](#záložka-rafinerie) · [Záložka Posádka](#záložka-posádka)
- [Komodity](#komodity)
- [Obchodní trasy](#obchodní-trasy)
- [Salvage](#salvage)
- [DPS kalkulačka](#dps-kalkulačka)
- [Deník](#deník)
- [Informace](#informace)
- [Nastavení](#nastavení)
- [Aktualizace](#aktualizace)
- [Když program sken nečte](#když-program-sken-nečte)
- [Soukromí a data](#soukromí-a-data)
- [Zdroje a poděkování](#zdroje-a-poděkování)

---

## Instalace a první spuštění

1. Stáhni `SCHelper.exe` z [Releases](https://github.com/JacobL-dot/sc-helper/releases/latest).
   Dej ho kamkoli, třeba na plochu.
2. Spusť ho. První start trvá pár sekund: soubor se nejdřív rozbalí.
3. Windows může ukázat modré okno „Systém Windows ochránil počítač“. Program nemá placený certifikát.
   Klikni na **Další informace** a pak na **Přesto spustit**.
4. Hru spusť na **hlavním monitoru**. SC Helper dej na druhý monitor. Nebo zapni volbu
   [Číst hru i pod tímto oknem](#nastavení) a dej okno přes hru.

Program startuje **launcherem**. Ten udělá krátkou kontrolu před letem: ceny, čtení obrazovky
(grafická karta nebo procesor), rozlišení hry a náklad lodi. Klikni na **VSTOUPIT** (nebo stiskni Enter,
mezerník nebo Esc). Launcher jde vypnout v Nastavení.

Běží jen jedna kopie programu. Druhé spuštění přenese otevřené okno dopředu.

## Okno programu

**Rozcestník** má sedm nástrojů. Každá dlaždice ukazuje živou hodnotu, třeba náklad v lodi nebo nejlepší
obchodní trasu právě teď.

| Nástroj | Co dělá |
|---|---|
| **Těžba** | Sken kamene, laser, náklad, rafinerie, prodej a dělení výdělku |
| **Salvage** | Hodnota RMC a stavebního materiálu a kde je prodat |
| **Obchodní trasy** | Kde koupit a kde prodat pro tvou loď a rozpočet |
| **Komodity** | Ceny všeho zboží: hledání, kde prodat a kde koupit |
| **DPS kalkulačka** | Zbraně lodi, poškození a čas na sestřelení |
| **Deník** | Výdělek za den, za týden a za hodinu hraní |
| **Informace** | Všechny tabulky na jednom místě: rudy, místa, lasery, moduly, salvage, rafinace |

**Hlavička** (nahoře):
- **‹** vrátí rozcestník.
- **RSI SLUŽBY** ukazuje stav serverů RSI: zelená = v provozu, oranžový trojúhelník = omezený provoz,
  červený křížek = mimo provoz, šedá = stav neznámý. Najeď myší a uvidíš každou službu.
  Klik otevře stránku stavu RSI.
- **♥ PODPOŘIT** otevře autorovu stránku Buy Me a Coffee.
- **CZ / EN** hned přepne jazyk. Okno zůstane na stejné stránce.

**Patička** (dole): metoda rafinace a stáří cen, pak pět tlačítek:

| Tlačítko | Co dělá |
|---|---|
| ⭮ | Obnovit ceny teď (pak 30 s odpočívá) |
| ⇱ | Okno vždy navrchu |
| ◉ | Uložit snímek čtených oblastí obrazovky (také **F9**, když je aktivní okno programu) |
| ▭ | Mini proužek nad hrou |
| ⚙ | Nastavení |

Okno si pamatuje velikost a místo. Písmo a rozvržení se řídí oknem a monitorem (1440p = 100 %,
1080p = 75 %). Úzké okno má jeden sloupec.

---

## Těžba

Nástroj Těžba má čtyři záložky: **Těžba**, **Obchod**, **Rafinerie** a **Posádka**.

<p align="center"><img src="docs/img/cs/mine.webp" width="860" alt="Stránka Těžba: hodnota kamene, náklad, laser, kam s tím"></p>

### Sken kamene

Naskenuj kámen ve hře. Když je vidět panel **VÝSLEDKY SKENU** (v anglické hře **SCAN RESULTS**),
program ho přečte a ukáže:

- **název rudy**, velikost v SCU a hmotnost,
- hodnotu **bez rafinace** (prodej rudy, jak je) a **po rafinaci**, v aUEC,
- **hodnotu za SCU** nákladu,
- kruh se složením a jeden řádek na rudu: kvalita (Q), podíl a hodnota po rafinaci.
  Najeď myší na řádek a uvidíš ceny bez rafinace a po ní a nejlepší a nejbližší místa.

Jak program hodnotu počítá:

- **bez rafinace** = SCU × průměrná cena surové rudy ve tvém systému pro ceny
- **po rafinaci** = SCU × výnos metody × (1 + bonus rafinerie) × cena rafinované rudy
- S rafinerií **Automaticky nejlepší** vezme program rafinerii s nejvyšší hodnotou ve tvém systému pro ceny.
  Řádek pod hodnotou ji jmenuje.

Další značky:

- **živě** = program panel právě čte. Starší kámen je ztlumený, dokud program nepřečte nový sken.
- **≥** = některá ruda nemá cenu, hodnota je jen dolní hranice.
- **Q 700+ crafting** a **Q 900+ prémie** značí dobrou kvalitu. Kvalita se zatím do ceny nepočítá.
- **Hra hlásí: nemožné vytěžit** = panel ve hře říká, že laser nestačí.
- Herní písmo kreslí 0 podobně jako 8. Když si program velikostí není jistý, napíše to a ukáže i druhou možnou hodnotu.
- **TĚŽIT / NECHAT** podle tvého prahu: výchozí vypnuto, zapneš ho v Nastavení.

Drahokamy z ROC nebo z ruční těžby se prodávají bez rafinace. Program u nich ukáže prodej rovnou.

### Radar

Pruh **Radar** nahoře čte číslo signatury uprostřed obrazovky ve skenovacím režimu. Ukáže, co znamená,
třeba `7 080  Beryl × 2`. Některá čísla mají dvě odpovědi; program ukáže obě. Pozná i panely vraků,
trosky lodí čtyř velikostí, ložiska pro ruční těžbu a pro ROC.

### Náklad lodi

Panel **Loď** čte panel nákladu ve hře (vpravo dole, **NÁKLAD** / **CARGO**):

- obsazené a volné místo, s proužkem, který ukáže i naskenovaný kámen,
- **kámen se vejde / nevejde** a kolik SCU je navíc (inert se zbavíš modulem FLTR),
- jeden řádek na rudu se SCU a hodnotou po rafinaci a součet **po rafinaci** a **bez rafinace**.

**Časovač Quantainia:** když je v lodi surové Quantainium, běží odpočet 25 minut (pak může vybuchnout).
Pod 10 minut zoranžoví, pod 5 minut zčervená.

Když program náklad nepřečte, volné místo počítá podle lodi z Nastavení.

### Zvládne to laser?

**Odhad** pro tvou loď, lasery, moduly a gadget (nastavíš je v [Nastavení](#nastavení)):

- **ANO, rezerva x %** nebo **NE, chybí x %**, s tím, co laser dá a co kámen chce,
- **Co pomůže**: až tři jiné výbavy tvé lodi, které kámen rozbijí,
- **Rady (LoudGuns)**: vzdálenost, výkon a jak využít víc hlav.

Počítá s komunitním modelem *BreakabilityChart* od mort13. Ve hře ověř, jestli kámen opravdu praskl.

### Kam s tím

Vyber **těžím u** (planeta, pás měsíce, Lagrangeův bod). Program ukáže:

- **Rafinerie**: nejbližší a nejlepší (s bonusem), i v jiném systému,
- **Prodej** nejcennější rudy: nejbližší a nejlepší místo, napřed cena bez rafinace, v závorce po rafinaci,
  vzdálenost v Gm.
- **⚠ PvP** značí místa, kde hráči často útočí.

### Mini proužek

<p align="center"><img src="docs/img/cs/mini.webp" width="560" alt="Mini proužek"></p>

Tlačítko **▭** změní okno na malý proužek nad hrou: kámen a jeho hodnota (nebo radar), náklad a jestli se
kámen vejde, a časovač Quantainia nebo nejbližší zakázka v rafinerii. **Celé okno** vrátí celé okno.

### Záložka Obchod

<p align="center"><img src="docs/img/cs/trade.webp" width="760" alt="Záložka Obchod"></p>

- **Tvůj náklad**: tři místa, která za celý náklad zaplatí nejvíc, **rudu hned** a **po rafinaci**.
  Napíše i to, kolik rafinace přidá nebo ubere.
- **Vybrat** místo. Částka se přenese do záložky Posádka. Druhý klik výběr zruší.
- **Najít komoditu**: hledání ve všech cenách, řazení podle názvu nebo ceny, klik na řádek ukáže nejlepší místa.

Těžba ukazuje průměr cen. Obchod ukazuje cenu na jednom místě, proto se čísla mohou lišit.

### Záložka Rafinerie

<p align="center"><img src="docs/img/cs/ref.webp" width="760" alt="Záložka Rafinerie"></p>

- **Nová zakázka z nákladu**: rafinerie, metoda, doba a poplatek (opiš je z terminálu, nebo nech „nevím“).
  **Zadat zakázku** ji přidá do seznamu.
- **Porovnání metod**: všech 9 metod pro rudu v lodi, s výnosem, dobou, poplatkem a ziskem proti prodeji
  rudy hned. Klik na metodu ji vybere. Doba a poplatek jsou odhad podle měření na CRU-L1.
- **Moje zakázky**: odpočet každé zakázky a její hodnota na místě, které vybereš v poli **Prodat na**.
  **Vyzvednuto** hotovou zakázku odebere.

### Záložka Posádka

<p align="center"><img src="docs/img/cs/crew.webp" width="760" alt="Záložka Posádka"></p>

- **Výdělek** se vezme z prodeje, který jsi vybral v záložce Obchod. Můžeš napsat vlastní číslo;
  **Vzít z Obchodu** ho vrátí.
- Přidej **náklady** a pak členy posádky s jejich **podíly**. Každý dostane
  (výdělek − náklady) × podíl ÷ součet podílů. Posádku si program pamatuje.

---

## Komodity

<p align="center"><img src="docs/img/cs/commodities.webp" width="760" alt="Komodity"></p>

Všechno zboží, se kterým obchody obchodují (asi 120 komodit). Hledání podle názvu, výběr systému, řazení podle
názvu, výkupu nebo rozdílu a skupiny: Rudy, Plyny, Salvage, Jídlo a zdraví, Zboží, Nelegální ⚠.

Klik na řádek (nebo Enter) otevře **kartu**: nejlepší výkup, nejlevnější nákup, zisk na SCU a 8 nejlepších
míst k prodeji a k nákupu, s poptávkou, zásobou a stářím ceny. ⚠ značí cenu starší než 7 dní.

## Obchodní trasy

<p align="center"><img src="docs/img/cs/routes.webp" width="760" alt="Obchodní trasy"></p>

Zadej **SCU** lodi, **rozpočet**, **systém** a kde začínáš (nebo kdekoli). **i do jiného systému** povolí skok.

Tabulka ukáže 15 nejlepších tras na jednu cestu, jednu na komoditu, i s tím, co náklad omezuje:
**LOĎ**, **PENÍZE**, **ZÁSOBA** nebo **POPTÁVKA**. Klik na trasu ukáže kroky: **kup** (kde a za kolik),
**leť** (vzdálenost) a **prodej**, a zisk. **Zapsat do deníku** zapíše zisk do deníku.

Ceny jsou z hlášení hráčů, nejvýš 30 dní staré. Zásobu ověř u terminálu.

## Salvage

<p align="center"><img src="docs/img/cs/salvage.webp" width="760" alt="Salvage"></p>

Vyber loď (Vulture, Salvation, Fortune, MOTH, Reclaimer, Hyun) a zadej SCU **RMC** a **stavebního materiálu**.
Uvidíš hodnotu nákladu a 5 nejlepších míst k prodeji každého materiálu, s cenou, poptávkou a částkou za tvé množství.

Program čte i zásobník v HUD hry (**BOX RMC x / y SCU**). RMC doplní sám, počítá plné boxy a loď pozná
podle velikosti zásobníku. **Nová jízda** začne počítat znovu. **Zapsat do deníku** zapíše hodnotu do deníku.

## DPS kalkulačka

<p align="center"><img src="docs/img/cs/dps.webp" width="760" alt="DPS kalkulačka"></p>

Vyber **svou loď** a měň **zbraně pilota** místo po místě (**Výchozí výbava** vrátí původní zbraně).
Uvidíš **DPS**, **alfu** (jedna salva) a **průměr za 60 s**.

Vyber **cílovou loď**: uvidíš její štít, trup a pancíř a **čas na sestřelení**.
Je to odhad: bez dobíjení štítu, bez minutí a bez přehřátí. Věže se nepočítají.

Data: Star Citizen Wiki API, hra 4.10.3, 258 lodí a 177 zbraní.

## Deník

<p align="center"><img src="docs/img/cs/log.webp" width="760" alt="Deník"></p>

- **Dnes**, **tento týden** (od pondělí) a **za hodinu směny**.
- Graf **posledních 7 dní**.
- **Zapsat** záznam: částka (záporná částka je náklad), druh (Těžba, Salvage, Obchod, Mise, Jiné) a poznámka.
- **Směna**: začni a ukonči čas hraní. Výdělek za hodinu počítá jen peníze vydělané během směny.
- Seznam záznamů za dnešek, tento týden nebo všechny. **×** záznam smaže po otázce.

Deník je jen na tvém počítači.

## Informace

<p align="center"><img src="docs/img/cs/info.webp" width="760" alt="Informace"></p>

Všechny tabulky s jedním hledáním: **rudy** (signatura radaru, odpor, nestabilita), **místa**, **lasery**,
**moduly a gadgety**, **salvage**, **trosky a ložiska**, **rafinace: metody**, **jak počítám**
a **zdroje a odkazy**.

Tabulky rud, míst a laserů jsou z Mining Guide 4.7 (LoudGuns, Frontier Consolidated).
Čísla laserů a modulů jsou ze Star Citizen Wiki pro hru 4.10.3.

---

## Nastavení

<p align="center"><img src="docs/img/cs/settings.webp" width="420" alt="Nastavení"></p>

Otevřeš ho tlačítkem **⚙** v patičce. **Uložit** změny uloží, **Zrušit** je zahodí.
Nastavení je v souboru `%APPDATA%\SCHelper\settings.json`.

| Volba | Výchozí | Co dělá |
|---|---|---|
| Styl okna | Hologram | Vzhled: Hologram, Terminál, mobiGlas, SC Helper, RSI, Drake, Origin, Aegis. Změní se hned. |
| Zdroj cen | Obojí | Ceny rafinované rudy z UEX, ze SC Trade Tools nebo z obou (vyhraje nejnovější hlášení). Ceny surové rudy jsou vždy z UEX. |
| Obnova cen | každých 5 min | 5 až 60 minut, nebo jen ručně (⭮). |
| Velikost | Automaticky | Velikost písma a okna: podle monitoru, nebo 75 % až 130 %. |
| Rozlišení hry | Automaticky | Automaticky (velikost monitoru), 1920×1080 nebo 2560×1440. Určuje, které oblasti obrazovky program čte. |
| Systém pro ceny | Všechny | Stanton, Pyro, Nyx nebo všechny. Průměrné ceny a rafinerie pro hodnotu kamene. |
| Loď | Prospector | Prospector, MOLE, Golem nebo Hyun. Velikost nákladu, když ho program nepřečte, a hlavy laseru. |
| Metoda rafinace | Dinyx Solventation | Metoda pro hodnotu po rafinaci. |
| Rafinerie | Automaticky nejlepší | Jedna rafinerie (její bonus), nebo automaticky ta nejlepší. |
| Ukazovat u kamene TĚŽIT / NECHAT | vypnuto | Verdikt podle tvého prahu. |
| Práh pro TĚŽIT | 15 000 aUEC/SCU | TĚŽIT, když je hodnota za SCU aspoň tolik. |
| Interval snímání | 0,5 s | Pauza mezi čteními, když panel skenu není vidět. |
| Číst text pomocí grafické karty | zapnuto | Rychlejší čtení (DirectML). Platí po restartu. |
| Okno vždy navrchu | vypnuto | Totéž jako ⇱ v patičce. |
| **Číst hru i pod tímto oknem** | vypnuto | Windows vynechá toto okno ze snímání obrazovky, takže program přečte hru pod ním. Okno pak ale zmizí i z OBS, ze streamu a ze snímků obrazovky. Potřebuje Windows 10 verze 2004 nebo novější. |
| Při startu ukázat úvodní okno | zapnuto | Launcher s kontrolou před letem. |
| Výnos metod rafinace | změřené | Výnos každé z 9 metod. Změřeno na terminálu rafinerie CRU-L1. |
| Těžební laser | Arbor MH1 | Výbava (předvolby LoudGuns), laser každé hlavy, moduly, gadget a jestli skenuješ z místa operátora. Používá ho [Zvládne to laser?](#zvládne-to-laser) |

## Aktualizace

Od verze 1.7.0 se program při startu jednou podívá na GitHub. Když vyjde nová verze, pod hlavičkou se objeví
pruh **Nová verze x.y.z je připravená**:

<p align="center"><img src="docs/img/cs/update.webp" width="760" alt="Pruh s aktualizací"></p>

- **AKTUALIZOVAT** stáhne nový `SCHelper.exe`, ověří jeho otisk SHA-256 a velikost, vymění soubor
  a spustí novou verzi.
- **Co je nového** otevře stránku vydání.
- **✕** pruh skryje do dalšího spuštění.

Když se něco nepovede, stará verze zůstane a pruh nabídne **STÁHNOUT RUČNĚ**.
Každé vydání má soubor `SCHelper.exe.sha256` s otiskem.

---

## Když program sken nečte

- Hru spusť na **hlavním monitoru**. Funguje okno, okno bez rámečku i celá obrazovka.
- Když obrazovku zároveň snímá jiný program (OBS, sdílení obrazovky v Discordu, overlay), Windows může snímání
  nepovolit. Program pak použije náhradní snímání, které vidí hru jen v okně nebo v okně **bez rámečku**
  (Borderless). Přepni hru na Borderless.
- Vyber správné **Rozlišení hry**, nebo nech **Automaticky**. Ultrawide monitory fungují (HUD je 16:9 uprostřed).
- FOV ve hře posouvá a zmenšuje panely. Program zvládne FOV zhruba 90 až 116. Na 1920×1080 je při FOV nad 110
  písmo velmi malé a program může číslici přečíst špatně.
- Když SC Helper leží přes panel skenu, zapni **Číst hru i pod tímto oknem**.
- Stav **nečitelné** = panel je vidět, ale nejde přečíst. Klikni na **◉** (nebo F9 v okně programu),
  dokud je panel vidět. Snímek najdeš v `%APPDATA%\SCHelper\snimky\`. Pošli ho autorovi.

## Soukromí a data

**Na tvém počítači** (`%APPDATA%\SCHelper`): nastavení, uložené ceny, zakázky rafinerie, posádka, deník,
snímky a záznam běhu (log). Poškozený soubor program nechá vedle s příponou `.bad`.

**Přes internet** program jen čte veřejná data, bez přihlášení a bez údajů o tobě:

| Kam | Proč | Kdy |
|---|---|---|
| [UEX](https://uexcorp.space) API | ceny, rafinerie, místa, vzdálenosti | při startu a podle volby Obnova cen |
| [SC Trade Tools](https://sc-trade.tools) | hlášení cen od hráčů (rafinovaná ruda) | s cenami, když zdroj není jen UEX |
| status.robertsspaceindustries.com | stav serverů RSI | při startu a každých 5 minut |
| GitHub releases | kontrola nové verze | jednou při startu; stažení až po **AKTUALIZOVAT** |

Program neposílá žádné snímky obrazovky, žádné nastavení a nic z deníku.

## Zdroje a poděkování

- Ceny: [UEX](https://uexcorp.space) a [SC Trade Tools](https://sc-trade.tools)
- Tabulky těžby, výbavy laserů, rady, místa s PvP a pravidlo Quantainia:
  **LoudGuns** a Frontier Consolidated, Mining Guide 4.7
- Model laseru: [BreakabilityChart od mort13](https://github.com/mort13) (MIT)
- Lodě a zbraně: [Star Citizen Wiki API](https://api.star-citizen.wiki)
- Čtení textu: RapidOCR (modely PaddleOCR) na onnxruntime
- Písma: Rajdhani, Exo 2, Barlow Condensed, Jost, Chakra Petch, Oxanium (SIL Open Font License)
- Obrázky v programu jsou vytvořené umělou inteligencí. Styly oken jsou vlastní kresba, bez log hry
  a výrobců lodí.

**Podpoř autora:** [Buy me a coffee ☕](https://buymeacoffee.com/JacobL)

Změny v každé verzi: [Releases](https://github.com/JacobL-dot/sc-helper/releases)

---

<sub>SC Helper je neoficiální fanouškovský nástroj. Nijak nesouvisí s Cloud Imperium Games.
Star Citizen® je registrovaná ochranná známka Cloud Imperium Rights LLC.</sub>
