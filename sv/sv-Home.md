<p align="center"><img src="images/woggle-banner.png" alt="Woggle"></p>

<p align="center"><img alt="platform: Linux | Windows" src="https://img.shields.io/badge/platform-Linux%20%7C%20Windows-1d1756?style=flat-square"> <img alt="network: ScoutLink" src="https://img.shields.io/badge/network-ScoutLink-e2007a?style=flat-square"> <img alt="based on: Halloy 2026.10" src="https://img.shields.io/badge/based%20on-Halloy%202026.10-bed600?style=flat-square"> <img alt="license: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-ecac00?style=flat-square"></p>

> [!NOTE]
> Wikin och dokumentationen har fått mycket hjälp av AI, eftersom jag inte orkade skriva massor av dokumentation själv. Vill du redigera den är det bara att köra. Hittar du fel, [skapa en issue](https://github.com/WoggleSL/woggle/issues) eller rätta sidan direkt.

En IRC-klient för moderering, gjord för ScoutLink-chanops, för Linux och Windows.

Woggle är en fork av [Halloy](https://github.com/squidowl/halloy) 2026.10, den öppna IRC-klienten från Halloys underhållare och bidragsgivare. Den är byggd med Rust och GUI-biblioteket [iced](https://github.com/iced-rs/iced/), och har GPL-3.0-licens, precis som Halloy. Den är ingen officiell Halloy-release och har ingen koppling till Halloy-projektet.

## Det här lägger Woggle till

- En ScoutLink-panel på högerklick för att varna, kicka eller ge ban med vald tid
- Snabbchatt med färdiga meddelanden i kategorier
- Flaggor: meddelanden som matchar ordlistor (no/da/sv/en) markeras för moderatorer
- Autosvar på PM och nicklista-grupper (IRCop, Ops, Voice, Users)
- ntfy-notiser, fönster för kanalmoder, chattloggar och uppdateringsfönster

Se [funktioner](https://github.com/WoggleSL/woggle/blob/main/functionalities.md) och [fönster och menyer](https://github.com/WoggleSL/woggle/blob/main/guis.md) för hela listan.

## Från Halloy

IRC-kärnan, pane-layouten, teman och konfigurationsformatet kommer från Halloy, inklusive IRCv3-stödet. Konfigurationssidorna här är Halloys referens och gäller fortfarande. Se [Installation](sv-Installation) för att skaffa Woggle och [Konfiguration](sv-Configuration) för konfigurationsfilen.

## Källkod

[github.com/WoggleSL/woggle](https://github.com/WoggleSL/woggle)

## Börja här

| | |
| --- | --- |
| **[Installation](sv-Installation)**<br>Skaffa Woggle på Linux eller Windows | **[Kom igång](sv-Getting-Started)**<br>Första anslutningen och ScoutLink-panelen |
| **[Funktioner](sv-Features)**<br>Allt Woggle lägger till i Halloy | **[Fönster och menyer](sv-Windows-and-Menus)**<br>Alla fönster, med skärmbilder |
| **[Kortkommandon](sv-Keybinds)**<br>Tangentbordsgenvägar | **[Flagglistor](sv-Flag-Lists)**<br>Hur flaggade meddelanden fungerar och hur du lägger till ord |
| **[Konfiguration](sv-Configuration)**<br>Konfigurationsfilen, avsnitt för avsnitt | **[Stats](Stats)** (engelska)<br>Hur mycket Woggle lägger till i Halloy, uppdateras vid varje push |
