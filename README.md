# SC Helper

**English** · [Česky](README.cs.md)

A companion app for **Star Citizen** on Windows. It reads the mining scan from your screen and tells you what
the rock is worth, whether your laser can crack it and where to sell it. It also has commodity prices, trade
routes, salvage, a DPS calculator, a refinery planner, a crew split and an earnings log.

<p align="center"><img src="docs/img/en/home.webp" width="760" alt="SC Helper home screen with seven tools"></p>

**[⬇ Download the latest version](https://github.com/JacobL-dot/sc-helper/releases/latest)** · free ·
Windows 10 / 11 · one file, no installation

> SC Helper is an unofficial fan tool. It only reads the screen. It does not read game memory, press keys or
> change anything in the game.

---

## Contents

- [Install and first start](#install-and-first-start)
- [The window](#the-window)
- [Mining](#mining)
  - [Rock scan](#rock-scan) · [Radar](#radar) · [Ship hold](#ship-hold) · [Can the laser crack it?](#can-the-laser-crack-it) · [Where to take it](#where-to-take-it) · [Mini strip](#mini-strip)
  - [Trade tab](#trade-tab) · [Refinery tab](#refinery-tab) · [Crew tab](#crew-tab)
- [Commodities](#commodities)
- [Trade routes](#trade-routes)
- [Salvage](#salvage)
- [DPS calculator](#dps-calculator)
- [Earnings log](#earnings-log)
- [Information](#information)
- [Settings](#settings)
- [Updates](#updates)
- [When the scan is not read](#when-the-scan-is-not-read)
- [Privacy and data](#privacy-and-data)
- [Sources and credits](#sources-and-credits)

---

## Install and first start

1. Download `SCHelper.exe` from [Releases](https://github.com/JacobL-dot/sc-helper/releases/latest).
   Put it anywhere, for example on the desktop.
2. Start it. The first start takes a few seconds: the file unpacks itself.
3. Windows can show a blue window "Windows protected your PC". The program has no paid code certificate.
   Click **More info** and then **Run anyway**.
4. Run the game on your **primary monitor**. Put SC Helper on a second monitor, or turn on
   [Read the game under this window too](#settings) and put it over the game.

The program starts with a **launcher**. It does a short pre-flight check: prices, screen reading
(graphics card or processor), game resolution and ship hold. Click **ENTER** (or press Enter, Space or Esc).
You can turn the launcher off in the settings.

Only one copy runs. A second start brings the open window to the front.

## The window

The **home screen** has seven tools. Each tile shows a live value, for example the hold in your ship or the
best trade route right now.

| Tool | What it does |
|---|---|
| **Mining** | Rock scan, laser check, ship hold, refinery, sale and crew split |
| **Salvage** | Value of RMC and construction material and where to sell them |
| **Trade routes** | Where to buy and where to sell for your ship and budget |
| **Commodities** | Prices of all goods: search, where to sell and where to buy |
| **DPS calculator** | Ship weapons, damage and time to kill |
| **Earnings log** | Earnings per day, per week and per hour of play |
| **Information** | All tables in one place: ores, places, lasers, modules, salvage, refining |

**Header** (top):
- **‹** goes back to the home screen.
- **RSI SERVICES** shows the state of the RSI servers: green = operational, amber triangle = degraded,
  red cross = down, grey = unknown. Point at it to see each service. A click opens the RSI status page.
- **♥ SUPPORT** opens the author's Buy Me a Coffee page.
- **CZ / EN** switches the language at once. The window stays on the same page.

**Footer** (bottom): the refining method and the age of the prices, then five buttons:

| Button | What it does |
|---|---|
| ⭮ | Refresh prices now (then it rests for 30 s) |
| ⇱ | Window always on top |
| ◉ | Save a snapshot of the screen areas (also **F9** while the program window is active) |
| ▭ | Mini strip over the game |
| ⚙ | Settings |

The window remembers its size and place. Text and layout scale with the window and the monitor
(1440p = 100 %, 1080p = 75 %). A narrow window uses one column.

---

## Mining

The mining tool has four tabs: **Mining**, **Trade**, **Refinery** and **Crew**.

<p align="center"><img src="docs/img/en/mine.webp" width="860" alt="Mining page: rock value, ship hold, laser check, where to sell"></p>

### Rock scan

Scan a rock in the game. When the panel **SCAN RESULTS** (or **VÝSLEDKY SKENU** in the Czech game) is visible,
the program reads it and shows:

- the **ore name**, size in SCU and mass,
- the value **raw** (sell the ore as it is) and **refined** (after the refinery), in aUEC,
- the **value per SCU** of your hold,
- a ring with the composition, and one row per ore: quality (Q), share and refined value.
  Point at a row to see raw and refined prices and the best and nearest places.

How the value is counted:

- **raw** = SCU × average raw price in your price system
- **refined** = SCU × yield of the method × (1 + refinery bonus) × refined price
- With refinery **Automatic best**, the program takes the refinery with the highest total in your price system.
  The line under the value says which one.

Other marks:

- **live** = the program reads the panel now. An older rock is dimmed until a new scan is read.
- **≥** = some ore has no price, so the value is only a lower limit.
- **Q 700+ crafting** and **Q 900+ premium** mark good quality. Quality is not counted in the price yet.
- **The game says: impossible to mine** = the game panel says the laser is not enough.
- The game font draws 0 like 8. When the size is unsure, the program says so and shows the second possible value.
- **MINE / LEAVE** with your threshold: off by default, turn it on in the settings.

Gems from ROC or hand mining are sold raw, so the program shows the sale value without refining.

### Radar

The **Radar** strip at the top reads the signature number in the middle of the screen in scan mode.
It shows what it means, for example `7,080  Beryl × 2`. Some numbers have two answers; the program shows both.
It also knows wreck panels, ship wrecks of four sizes, hand-mining deposits and ROC deposits.

### Ship hold

The **Ship** panel reads the hold panel of the game (bottom right, **CARGO** / **NÁKLAD**):

- used and free space, with a bar that also shows the scanned rock,
- **the rock fits / does not fit**, and how many SCU are too much (drop inert with a FLTR module),
- one row per ore with SCU and refined value, and the total **refined** and **raw**.

**Quantainium timer:** when the hold has raw Quantainium, a countdown of 25 minutes starts (it can explode then).
It turns amber at 10 minutes and red at 5 minutes.

When the hold is not read, the program uses the ship from the settings for the free space.

### Can the laser crack it?

An **estimate** for your ship, lasers, modules and gadget (set them in [Settings](#settings)):

- **YES, x % to spare** or **NO, x % short**, with what the laser gives and what the rock needs,
- **What helps**: up to three other setups of your ship that crack the rock,
- **Tips (LoudGuns)**: distance, power and how to use more heads.

It uses the community model *BreakabilityChart* by mort13. Check in the game whether the rock really cracked.

### Where to take it

Pick **mining at** (planet, moon belt, Lagrange point). The program shows:

- **Refinery**: the nearest one and the best one (with its bonus), also in other systems,
- **Sale** of the most valuable ore: the nearest and the best place, raw price first, refined in brackets,
  distance in Gm.
- **⚠ PvP** marks places where players often attack.

### Mini strip

<p align="center"><img src="docs/img/en/mini.webp" width="560" alt="Mini strip"></p>

The **▭** button turns the window into a small strip over the game: the rock and its value (or the radar),
the hold and whether the rock fits, and the Quantainium timer or the next refinery order.
**Full window** brings the whole window back.

### Trade tab

<p align="center"><img src="docs/img/en/trade.webp" width="760" alt="Trade tab"></p>

- **Your cargo**: the three places that pay most for the whole hold, **raw now** and **refined**.
  It also says how much refining adds or takes away.
- **Select** a place. The money goes to the Crew tab. Click again to cancel.
- **Find a commodity**: search all prices, sort by name or price, click a row for the best places.

The Mining page shows average prices. The Trade tab shows the price at one place, so the numbers can differ.

### Refinery tab

<p align="center"><img src="docs/img/en/ref.webp" width="760" alt="Refinery tab"></p>

- **New order from hold**: refinery, method, time and fee (copy them from the terminal, or leave "don't know").
  **Create order** adds it to your list.
- **Method comparison**: all 9 methods for the ore in your hold, with yield, time, fee and gain against
  selling the raw ore now. Click a method to pick it. Time and fee are estimates measured at CRU-L1.
- **My orders**: a countdown for each order and its value at the place you pick in **Sell at**.
  **Collected** removes a finished order.

### Crew tab

<p align="center"><img src="docs/img/en/crew.webp" width="760" alt="Crew tab"></p>

- **Earnings** come from the sale you picked in the Trade tab. You can type your own number;
  **Take from Trade** switches back.
- Add **costs**, then add crew members with their **shares**. Each member gets
  (earnings − costs) × share ÷ all shares. The crew is remembered.

---

## Commodities

<p align="center"><img src="docs/img/en/commodities.webp" width="760" alt="Commodities"></p>

All goods that shops trade (about 120). Search by name, pick a system, sort by name, sell price or margin,
and filter by group: Ores, Gases, Salvage, Food and health, Goods, Illegal ⚠.

Click a row (or press Enter) for the **card**: best sell price, cheapest buy price, profit per SCU and the
8 best places to sell and to buy, with demand, stock and the age of the price. ⚠ marks a price older than 7 days.

## Trade routes

<p align="center"><img src="docs/img/en/routes.webp" width="760" alt="Trade routes"></p>

Type your ship's **SCU**, your **budget**, the **system** and where you start (or anywhere).
**also to another system** allows jumps.

The table shows the 15 best routes for one trip, one per commodity, with what limits the load:
**SHIP**, **MONEY**, **STOCK** or **DEMAND**. Click a route for the steps: **buy** (where and for how much),
**fly** (distance) and **sell**, and the profit. **Add to earnings log** writes the profit to the earnings log.

Prices are player reports, at most 30 days old. Check the stock at the terminal.

## Salvage

<p align="center"><img src="docs/img/en/salvage.webp" width="760" alt="Salvage"></p>

Pick your ship (Vulture, Salvation, Fortune, MOTH, Reclaimer, Hyun) and type the SCU of **RMC** and
**construction material**. You see the value of the load and the 5 best places to sell each material,
with the price, the demand and what you get for your amount.

The program also reads the buffer in the game HUD (**BOX RMC x / y SCU**). It fills in RMC by itself,
counts the full boxes and picks the ship by the buffer size. **New run** starts the count again.
**Add to earnings log** writes the value to the earnings log.

## DPS calculator

<p align="center"><img src="docs/img/en/dps.webp" width="760" alt="DPS calculator"></p>

Pick **your ship** and change the **pilot guns** slot by slot (**Stock loadout** puts the stock weapons back).
You see **DPS**, **alpha** (one salvo) and the **60 s average**.

Pick a **target ship** to see its shield, hull and armour and the **time to kill**.
It is an estimate: no shield regeneration, no misses and no overheating. Turrets are not counted.

Data: Star Citizen Wiki API, game 4.10.3, 258 ships and 177 weapons.

## Earnings log

<p align="center"><img src="docs/img/en/log.webp" width="760" alt="Earnings log"></p>

- **Today**, **this week** (from Monday) and **per hour of shift**.
- A bar chart of the **last 7 days**.
- **Add** an entry: amount (a minus amount is a cost), kind (Mining, Salvage, Trade, Missions, Other) and a note.
- **Shift**: start and end your play time. Earnings per hour count only money made during a shift.
- The entry list for today, this week or all. **×** deletes an entry after a question.

The log stays on your computer only.

## Information

<p align="center"><img src="docs/img/en/info.webp" width="760" alt="Information"></p>

All tables with one search: **ores** (radar signature, resistance, instability), **places**, **lasers**,
**modules and gadgets**, **salvage**, **wrecks and deposits**, **refining methods**, **how I calculate**
and **sources and links**.

Ore, place and laser tables are from the Mining Guide 4.7 (LoudGuns, Frontier Consolidated).
Laser and module numbers are from the Star Citizen Wiki for game 4.10.3.

---

## Settings

<p align="center"><img src="docs/img/en/settings.webp" width="420" alt="Settings"></p>

Open them with **⚙** in the footer. **Save** keeps the changes; **Cancel** throws them away.
Settings are saved in `%APPDATA%\SCHelper\settings.json`.

| Setting | Default | What it does |
|---|---|---|
| Window style | Hologram | The look: Hologram, Terminál, mobiGlas, SC Helper, RSI, Drake, Origin, Aegis. Changes at once. |
| Price source | Both | Refined prices from UEX, SC Trade Tools or both (newest report wins). Raw prices always come from UEX. |
| Price refresh | every 5 min | 5 to 60 minutes, or only by hand (⭮). |
| Size | Automatic | Text and window size: automatic by monitor, or 75 % to 130 %. |
| Game resolution | Automatic | Automatic (monitor size), 1920×1080 or 2560×1440. Which screen areas are read. |
| Price system | All | Stanton, Pyro, Nyx or all. Average prices and refineries for the rock value. |
| Ship | Prospector | Prospector, MOLE, Golem or Hyun. Hold size when the hold is not read, and the laser heads. |
| Refining method | Dinyx Solventation | The method for the refined value. |
| Refinery | Automatic best | One refinery (its bonus), or the best one automatically. |
| Show MINE / LEAVE on the rock | off | A verdict by your threshold. |
| Threshold for MINE | 15,000 aUEC/SCU | MINE when the value per SCU is at least this. |
| Scan interval | 0.5 s | Pause between reads while no scan panel is visible. |
| Read text with the graphics card | on | Faster reading (DirectML). Applies after a restart. |
| Window always on top | off | Same as ⇱ in the footer. |
| **Read the game under this window too** | off | Windows leaves this window out of screen capture, so the program reads the game under it. The window then also disappears from OBS, streams and screenshots. Needs Windows 10 version 2004 or newer. |
| Show the launcher at start | on | The pre-flight launcher. |
| Refining yields | measured | The yield of each of the 9 methods. Measured at the CRU-L1 refinery terminal. |
| Mining laser | Arbor MH1 | Setup (LoudGuns presets), lasers of each head, modules, gadget, and whether you scan from the operator seat. Used by [Can the laser crack it?](#can-the-laser-crack-it) |

## Updates

From version 1.7.0 the program checks GitHub once at start. When a new version is out, a strip under the header
says **New version x.y.z is ready**:

<p align="center"><img src="docs/img/en/update.webp" width="760" alt="Update strip"></p>

- **UPDATE** downloads the new `SCHelper.exe`, checks its SHA-256 fingerprint and size, swaps the file and
  starts the new version.
- **What's new** opens the release page.
- **✕** hides the strip until the next start.

When something fails, the old version stays and the strip offers **DOWNLOAD BY HAND**.
Each release has the file `SCHelper.exe.sha256` with the fingerprint.

---

## When the scan is not read

- Run the game on the **primary monitor**. Windowed, borderless and fullscreen all work.
- When another program captures the screen at the same time (OBS, Discord screen share, an overlay),
  Windows may refuse the capture. The program then uses a second method that sees the game only in
  windowed or **borderless** mode. Switch the game to borderless.
- Pick the right **Game resolution**, or leave **Automatic**. Ultrawide monitors work (the HUD is 16:9 in the middle).
- Game FOV moves and shrinks the panels. The program handles FOV about 90 to 116. On 1920×1080 with FOV above
  110 the text is very small and a digit can be misread.
- If SC Helper lies over the scan panel, turn on **Read the game under this window too**.
- Status **unreadable** = the panel is visible but cannot be read. Click **◉** (or F9 in the program window)
  while the panel is visible. The snapshot goes to `%APPDATA%\SCHelper\snimky\`. Send it to the author.

## Privacy and data

**On your computer** (`%APPDATA%\SCHelper`): settings, the price cache, refinery orders, the crew,
the earnings log, snapshots and a log file. A damaged file is kept next to it with the extension `.bad`.

**Over the internet** the program only reads public data, with no login and no data about you:

| Where | What for | When |
|---|---|---|
| [UEX](https://uexcorp.space) API | prices, refineries, places, distances | at start and by the price refresh setting |
| [SC Trade Tools](https://sc-trade.tools) | player price reports (refined ore) | with the prices, unless the source is UEX only |
| status.robertsspaceindustries.com | RSI server state | at start and every 5 minutes |
| GitHub releases | new version check | once at start; the download only after **UPDATE** |

The program sends no screenshots, no settings and nothing from your log.

## Sources and credits

- Prices: [UEX](https://uexcorp.space) and [SC Trade Tools](https://sc-trade.tools)
- Mining tables, laser setups, tips, PvP places and the Quantainium rule:
  **LoudGuns** and Frontier Consolidated, Mining Guide 4.7
- Laser model: [BreakabilityChart by mort13](https://github.com/mort13) (MIT)
- Ships and weapons: [Star Citizen Wiki API](https://api.star-citizen.wiki)
- Text reading: RapidOCR (PaddleOCR models) on onnxruntime
- Fonts: Rajdhani, Exo 2, Barlow Condensed, Jost, Chakra Petch, Oxanium (SIL Open Font License)
- Pictures in the program were made with AI. The window styles are own drawings, without logos of the game
  or of ship makers.

**Support the author:** [Buy me a coffee ☕](https://buymeacoffee.com/JacobL)

Changes of each version: [Releases](https://github.com/JacobL-dot/sc-helper/releases)

---

<sub>SC Helper is an unofficial fan tool. It is not affiliated with Cloud Imperium Games.
Star Citizen® is a registered trademark of Cloud Imperium Rights LLC.</sub>
