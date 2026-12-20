<div align="center">

<img src="docs/imagens/logo.png" width="96" alt="Albion Trade & Refine Pro logo" />

# Albion Trade & Refine Pro

**Know what to buy, where to sell it and at what price.**<br>
Market analysis for Albion Online (Europe, Americas and Asia servers), based on what actually sells.

[![Version](https://img.shields.io/github/v/release/ricardodzn/Albion-Trade-Refine-Pro?label=version&color=E3A942&labelColor=0D0E11)](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/releases/latest)
[![Downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fricardodzn%2FAlbion-Trade-Refine-Pro%2Fmain%2Fbadges%2Fdownloads.json&cacheSeconds=3600&labelColor=0D0E11)](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?labelColor=0D0E11)
![Free](https://img.shields.io/badge/price-free-3FCF7F?labelColor=0D0E11)

### [⬇ Download for Windows](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/releases/latest)

[Features](#features) · [Installation](#installation) · [How prices work](#how-prices-work) · [Security](#security-and-privacy) · [FAQ](#faq) · [**Português**](README.md)

<br>

<img src="docs/imagens/em-alta-en.png" width="920" alt="Trending screen: best-selling profitable items, the price to list at and units sold in 1, 6 and 24 hours" />

</div>

<br>

## Why use it

The cheapest order on the market is not the price things sell at. It may be an absurd order nobody buys, or a single unit that is gone in minutes.

This app combines prices from **seven cities and the Black Market** with **real sales from the last hours**. You get the price you can actually sell at, and the profit left after taxes, fees, station costs and resource returns.

## Features

| | |
|---|---|
| **Economic intelligence** | Say how much silver, time and focus you have: **Capital** compares flipping, Black Market, transport, refining, crafting, enchanting, your island and focus on the same scale and tells you where to put your silver and why. The **Assistant** answers questions like «I have 5 million, where should I invest?» with the calculations shown, no AI |
| **Net worth, market and production chain** | Your capital, stock and sales with realized and estimated profit kept apart, and how much of the forecast profit you actually made; the best opportunities, how long they usually last, and price trends; and for each product, whether buying ready, buying refined, refining yourself or crafting the .0 and enchanting pays most. Any opportunity goes to the order simulator, Net worth or the Shopping list in one click |
| **Dashboard** | Your day at a glance on startup: best opportunity, best refining, what your focus earns, market status, your orders, purchases, alerts and your island. Each number opens its tool |
| **Island** | Enter your level, city, capital, focus and time and press **ANALYZE ISLAND**: what to build, what to produce on each plot, when to collect, how much to buy and sell and the net profit to expect, with three strategies, a forecast and «what if» scenarios |
| **Trending** | Items selling at a profit: units sold in 1 h, 6 h and 24 h (in real time), the last sale, trend, the price to list at and estimated time to sell |
| **Flip** | Choose where you buy and where you sell: between cities, within one city or to the Black Market |
| **Refining bonuses** | Where to refine each resource, how much returns and what is worth it today, including the game's daily bonuses (you set them once a day) |
| **Refining plan** | Say what you want to refine and how many: see what to buy and where, where to refine and sell, which mount to take and how much to trust the numbers, with your specialization |
| **Craft and enchant** | Crafting with city and daily bonuses, labourer journals, your specialization and the expected quality of each piece; compares crafting enchanted with crafting the .0 and enchanting it; shows the fame of each craft (with Premium), what each 1,000 fame costs and how much fame you can make per day, and can avoid Caerleon and Brecilien |
| **Focus of the day** | Where your focus pays most today across everything that can be refined, crafted or grown on your island |
| **Item** | Prices in every city, charts, sales by city, a side-by-side comparison of every way to profit from an item, and an order simulator: what buying and selling really costs with the existing orders |
| **Orders and alerts** | Tracks your orders and tells you when someone undercuts you. Price alerts on screen and, optionally, on Discord |

**Also:** a shopping list by city with weight and mount, server choice (Europe, Americas or Asia), an investment plan for your capital, profit per hour of your time, zone routes, Roads of Avalon and favourites. Available in English and Portuguese.

<details>
<summary><b>More screenshots</b></summary>
<br>

**Economic intelligence: Capital**
<img src="docs/imagens/capital-en.png" alt="Capital: where to put your silver, with profit per day, ROI and why each choice" />

**Assistant**
<img src="docs/imagens/assistente-en.png" alt="Assistant: question and answer with the calculations shown" />

**Production chain**
<img src="docs/imagens/cadeia-en.png" alt="Production chain: four ways to produce the same item, side by side" />

**Dashboard**
<img src="docs/imagens/painel-en.png" alt="Dashboard: best opportunity, refining, focus of the day, market status and your things" />

**Island**
<img src="docs/imagens/ilha-en.png" alt="Island: best combination, strategies and what to do on each plot" />

**Refining plan**
<img src="docs/imagens/plano-refino-en.png" alt="Refining plan: materials to buy, cities, profit and confidence" />

**Focus of the day**
<img src="docs/imagens/foco-do-dia-en.png" alt="Focus of the day: where focus pays most across refining and crafting" />

**Flip: Fort Sterling to the Black Market**
<img src="docs/imagens/flip-en.png" alt="Flip screen with city selection and filters" />

**Refining bonuses**
<img src="docs/imagens/bonus-refino-en.png" alt="Refining bonuses by city and daily bonuses" />

</details>

## Installation

1. Download **`AlbionTradeRefinePro-win-Setup.exe`** from the [latest release](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/releases/latest).
2. Run it. It installs for your user only and needs no administrator rights.
3. New versions install themselves, and your data is kept.

> [!NOTE]
> The installer has no paid digital signature yet, so Windows SmartScreen may show a warning. To continue, choose **More info › Run anyway**. You can check the file against `SHA256SUMS.txt` with `Get-FileHash .\AlbionTradeRefinePro-win-Setup.exe` in PowerShell.

**Requirements:** 64-bit Windows 10 or 11, an internet connection and about 350 MB of disk space. .NET is included.

To switch language, open **Configurações › Idioma** (Settings › Language).

## How prices work

Prices come from the [Albion Online Data Project](https://www.albion-online-data.com/). They are sent by players running the **Albion Data Client** while they play, and reach the app within seconds.

- **Every price shows how long ago it was seen.** Green is recent, red is old.
- **Unknown values show as «—».** The app never makes numbers up to fill gaps.
- **Implausible prices are flagged** or hidden, and suggested sale prices stay close to what has been selling.

> [!TIP]
> Some cities have few players sending prices. With the [Albion Data Client](https://europe.albion-online-data.com/client) running, the items you open in the in-game market update right away, for you and everyone else.

## Security and privacy

- **It does not touch the game.** No memory reading, no code injection, no automation and no network interception.
- **No accounts and no telemetry.** Your data stays on your PC, in `%LocalAppData%\AlbionTradePro`.
- **Connections:** only price sources, official game icons, GitHub for updates and Discord, the last one only if you set it up.
- **Every version passes automated tests** before it is published.
- **VirusTotal:** the [report for version 0.29.1](https://www.virustotal.com/gui/file/d550f18b526d05cc856dac85d1bf9fa566ffa11a04e0b9bac9cebc1dea1bfde5) shows no detection in 64 of 65 engines. The single alert is heuristic (Trapmine), common for recent unsigned programs.

## FAQ

<details>
<summary><b>Is it allowed by Albion Online?</b></summary>
<br>
The app does not interact with the game client or automate anything: it only analyses public market prices. It is an independent project, not officially approved by Sandbox Interactive.
</details>

<details>
<summary><b>Is the profit guaranteed?</b></summary>
<br>
No. It is calculated from the prices and sales known at that moment, and markets change. Check the price in game before buying, especially if it is a few hours old.
</details>

<details>
<summary><b>Does it work on the Americas and Asia servers?</b></summary>
<br>
Yes. Pick the server in Settings: each one keeps its own prices, stored separately. The change applies after restarting the app.
</details>

<details>
<summary><b>Is the source code available?</b></summary>
<br>
No. This repository holds the installers, the notes for each version and the changelog.
</details>

## Help

Found a bug or have an idea? [Open an issue](https://github.com/ricardodzn/Albion-Trade-Refine-Pro/issues/new/choose). Changes in each version are in the [changelog](CHANGELOG.md) (in Portuguese).

---

<div align="center">
<sub>Independent project, not affiliated with Sandbox Interactive GmbH. Albion Online is a trademark of Sandbox Interactive GmbH.<br>
Market data: <a href="https://www.albion-online-data.com/">Albion Online Data Project</a>.</sub>
</div>
