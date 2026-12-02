# Interne buffere

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Internal-Buffers)

Interne buffere er buffere, der håndteres af Woggle i stedet for af en IRC-server.

Du kan åbne dem fra brugermenuen eller kommandolinjen. Du kan også
[tilføje dem til sidebaren](da-Sidebar#internal-buffers).

- **Kanalovervågning** viser beskeder fra alle kanaler, du er i, ét sted.
  [Konfiguration](da-Channel-Monitor)
- **Highlights** viser beskeder, der fremhævede dig.
  [Konfiguration](da-Highlights)
- **Logge** viser Woggles logbeskeder.
  [Konfiguration](da-Logs)
- **Filoverførsler** viser dine aktive og afsluttede filoverførsler.
  [Konfiguration](da-File-Transfer)
- **Kanaloversigt** viser de kanaler, der findes på en server.
  [Konfiguration af klikhandling](da-Actions#click_channel_discovery)
- **Konfigurationseditor** lader dig redigere Woggles konfiguration inde i Woggle.
- **Søgning** søger i beskeder på tværs af alle servere, kanaler og queries.
  Se [Søgning](#søgning).

Du kan ændre, hvordan interne buffere åbnes, med
[handlingen `open_internal`](da-Actions#open_internal).

## Søgning

Åbn Søgning fra kommandolinjen, brugermenuen,
[tastebindingen `search`](da-Keyboard), et nicks kontekstmenu
(«Search messages») eller med `/search [tekst]`.

Søgningen matcher hele ord og det sidste ord, mens du skriver det, så `rel` finder
«release». Resultaterne vises med de nyeste først, og nye matchende beskeder føjes til
toppen, mens resultaterne er rullet til toppen. Klik på kanalnavnet i et
resultat for at springe til beskeden.

- `"præcis frase"` matcher ord, der står ved siden af hinanden.
- `from:nick` viser kun beskeder fra `nick`.
- `in:#channel` viser kun beskeder i `#channel` (eller i en query med et nick).

Der søges kun i beskeder sendt af brugere. Historik fra før Woggle gemte den
i SQLite bliver søgbar, når dens buffer er blevet åbnet.
