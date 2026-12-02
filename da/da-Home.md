<p align="center"><img src="images/woggle-banner.png" alt="Woggle"></p>

<p align="center"><img alt="platform: Linux | Windows" src="https://img.shields.io/badge/platform-Linux%20%7C%20Windows-1d1756?style=flat-square"> <img alt="network: ScoutLink" src="https://img.shields.io/badge/network-ScoutLink-e2007a?style=flat-square"> <img alt="based on: Halloy 2026.10" src="https://img.shields.io/badge/based%20on-Halloy%202026.10-bed600?style=flat-square"> <img alt="license: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-ecac00?style=flat-square"></p>

> [!NOTE]
> Wiki og dokumentation er lavet med meget hjælp fra AI, fordi jeg ikke gad skrive en masse dokumentation selv. Hvis du vil redigere den, er du velkommen til det. Hvis du finder fejl, [opret en issue](https://github.com/WoggleSL/woggle/issues) eller ret siden direkte.

En IRC-klient til moderering, lavet til ScoutLink-chanops, til Linux og Windows.

Woggle er en fork af [Halloy](https://github.com/squidowl/halloy) 2026.10, den åbne IRC-klient fra Halloy-vedligeholderne og bidragsyderne. Den er bygget med Rust og GUI-biblioteket [iced](https://github.com/iced-rs/iced/), og har GPL-3.0-licens, ligesom Halloy. Den er ikke en officiel Halloy-udgivelse og har ingen tilknytning til Halloy-projektet.

## Det her tilføjer Woggle

- Et ScoutLink-panel på højreklik til at advare, kicke eller give ban med valgt tid
- Hurtigchat med færdige beskeder i kategorier
- Flag: beskeder, der rammer ordlister (no/da/sv/en), bliver markeret til moderatorer
- Autosvar på PM og nikliste-grupper (IRCop, Ops, Voice, Users)
- ntfy-notifikationer, vindue til kanaltilstande, chatlogs og opdateringsvindue

Se [funktioner](https://github.com/WoggleSL/woggle/blob/main/functionalities.md) og [vinduer og menuer](https://github.com/WoggleSL/woggle/blob/main/guis.md) for hele listen.

## Fra Halloy

IRC-kernen, pane-opsætningen, temaerne og konfigurationsformatet kommer fra Halloy, inklusive IRCv3-understøttelsen. Konfigurationssiderne her er Halloys reference og gælder stadig. Se [Installation](da-Installation) for at få Woggle og [Konfiguration](da-Configuration) for konfigurationsfilen.

## Kildekode

[github.com/WoggleSL/woggle](https://github.com/WoggleSL/woggle)

## Start her

| | |
| --- | --- |
| **[Installation](da-Installation)**<br>Få Woggle på Linux eller Windows | **[Kom i gang](da-Getting-Started)**<br>Første forbindelse og ScoutLink-panelet |
| **[Funktioner](da-Features)**<br>Alt, hvad Woggle tilføjer til Halloy | **[Vinduer og menuer](da-Windows-and-Menus)**<br>Alle vinduer, med skærmbilleder |
| **[Genveje](da-Keybinds)**<br>Tastaturgenveje | **[Flaglister](da-Flag-Lists)**<br>Hvordan flaggede beskeder virker, og hvordan du tilføjer ord |
| **[Konfiguration](da-Configuration)**<br>Konfigurationsfilen, afsnit for afsnit | **[Stats](Stats)** (engelsk)<br>Hvor meget Woggle tilføjer til Halloy, opdateres ved hvert push |
