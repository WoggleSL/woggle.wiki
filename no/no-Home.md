<p align="center"><img src="images/woggle-banner.png" alt="Woggle"></p>

<p align="center"><img alt="platform: Linux | Windows" src="https://img.shields.io/badge/platform-Linux%20%7C%20Windows-1d1756?style=flat-square"> <img alt="network: ScoutLink" src="https://img.shields.io/badge/network-ScoutLink-e2007a?style=flat-square"> <img alt="based on: Halloy 2026.10" src="https://img.shields.io/badge/based%20on-Halloy%202026.10-bed600?style=flat-square"> <img alt="license: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-ecac00?style=flat-square"></p>

> [!NOTE]
> Wiki og dokumentasjon er skrevet med mye hjelp fra AI, siden jeg ikke orket å skrive masse dokumentasjon selv. Vil du redigere, er det bare å gjøre det. Finner du feil, [opprett en issue](https://github.com/WoggleSL/woggle/issues) eller rett siden direkte.

En IRC-klient for moderering, laget for ScoutLink-chanops, til Linux og Windows.

Woggle er en fork av [Halloy](https://github.com/squidowl/halloy) 2026.10, den åpne IRC-klienten fra Halloy-vedlikeholderne og bidragsyterne. Den er bygget med Rust og GUI-biblioteket [iced](https://github.com/iced-rs/iced/), og har GPL-3.0-lisens, akkurat som Halloy. Den er ikke en offisiell Halloy-utgave og har ingen tilknytning til Halloy-prosjektet.

## Dette legger Woggle til

- Et ScoutLink-panel på høyreklikk for å advare, kicke eller gi ban med valgt tid
- Hurtigchat med ferdige meldinger i kategorier
- Flagg: meldinger som treffer ordlister (no/da/sv/en) merkes for moderatorer
- Autosvar på PM og nikkliste-grupper (IRCop, Ops, Voice, Users)
- ntfy-varsler, vindu for kanalmoduser, chatlogger og oppdateringsvindu

Se [funksjoner](https://github.com/WoggleSL/woggle/blob/main/functionalities.md) og [vinduer og menyer](https://github.com/WoggleSL/woggle/blob/main/guis.md) for hele listen.

## Fra Halloy

IRC-kjernen, pane-oppsettet, temaene og konfigurasjonsformatet kommer fra Halloy, inkludert IRCv3-støtten. Konfigurasjonssidene her er Halloys referanse og gjelder fortsatt. Se [Installasjon](no-Installation) for å skaffe Woggle og [Konfigurasjon](no-Configuration) for konfigurasjonsfilen.

## Kildekode

[github.com/WoggleSL/woggle](https://github.com/WoggleSL/woggle)

## Start her

| | |
| --- | --- |
| **[Installasjon](no-Installation)**<br>Få Woggle på Linux eller Windows | **[Kom i gang](no-Getting-Started)**<br>Første tilkobling og ScoutLink-panelet |
| **[Funksjoner](no-Features)**<br>Alt Woggle legger til i Halloy | **[Vinduer og menyer](no-Windows-and-Menus)**<br>Alle vinduer, med skjermbilder |
| **[Hurtigtaster](no-Keybinds)**<br>Tastatursnarveier | **[Flaggelister](no-Flag-Lists)**<br>Hvordan flaggede meldinger fungerer og hvordan du legger til ord |
| **[Konfigurasjon](no-Configuration)**<br>Konfigurasjonsfilen, del for del | **[Stats](Stats)** (engelsk)<br>Hvor mye Woggle legger til i Halloy, oppdateres ved hver push |
