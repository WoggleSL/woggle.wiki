# Interne buffere

*Oversatt fra [engelsk](no-Internal-Buffers). Rediger gjerne på GitHub.*

Interne buffere er buffere som styres av Woggle i stedet for av en IRC-server.

Du kan åpne dem fra brukermenyen eller kommandolinjen (command bar). Du kan også
[legge dem til i sidefeltet](no-Sidebar#internal-buffers).

- **Kanalmonitor** viser meldinger fra alle kanaler du er med i, samlet på ett sted.
  [Oppsett](no-Channel-Monitor)
- **Highlights** viser meldinger der du ble uthevet.
  [Oppsett](no-Highlights)
- **Logs** viser loggmeldinger fra Woggle.
  [Oppsett](no-Logs)
- **File Transfers** viser aktive og fullførte filoverføringer.
  [Oppsett](no-File-Transfer)
- **Channel Discovery** viser kanaler som finnes på en server.
  [Oppsett av klikkhandling](no-Actions#click_channel_discovery)
- **Config Editor** lar deg redigere Woggles konfigurasjon inne i Woggle.
- **Search** søker i meldinger på tvers av alle servere, kanaler og queries.
  Se [Søk](#søk).

Du kan endre hvordan interne buffere åpnes med
[handlingen `open_internal`](no-Actions#open_internal).

## Søk

Åpne Search fra kommandolinjen (command bar), brukermenyen,
[hurtigtasten `search`](no-Keyboard), en brukers kontekstmeny
(«Search messages»), eller med `/search [tekst]`.

Søket treffer hele ord, og det siste ordet mens du skriver det, så `rel` finner
«release». Resultatene vises med de nyeste først, og nye treff legges inn
øverst så lenge resultatene er rullet til toppen. Klikk på kanalnavnet i et
resultat for å hoppe til meldingen.

- `"exact phrase"` treffer ord som står ved siden av hverandre.
- `from:nick` viser bare meldinger fra `nick`.
- `in:#channel` viser bare meldinger i `#channel` (eller i en query med en nick).

Bare meldinger sendt av brukere blir søkt i. Historikk fra før Woggle begynte å
lagre den i SQLite blir søkbar når bufferen er åpnet.
