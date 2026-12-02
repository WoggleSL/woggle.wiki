# Avinstallere Woggle

Denne siden er en oversettelse. Hjelp til å forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/no-Uninstallation)

## Fjern programmet

- Linux: slett `woggle`-binærfilen (og `woggle.png`) der du pakket den ut. Hvis du brukte ScoutLink-installasjonsprogrammet, fjern det det installerte.
- Windows: slett `woggle.exe` og `woggle.ico`.

## Fjern data

Woggle deler mapper med Halloy. Hvis du også bruker Halloy, slett bare filene som hører til Woggle.

### Historikk, logger og andre tilstandsdata

* Windows: `%AppData%\Roaming\halloy`
* Linux: `$XDG_DATA_HOME/halloy` eller `$HOME/.local/share/halloy`

### Konfigurasjon og temaer

Konfigurasjon (inkludert egne tillegg til flaggelistene i `flags/`), lyder og temaer:

* Windows: `%AppData%\halloy`
* Linux: `$XDG_CONFIG_HOME/halloy` eller `$HOME/.config/halloy`
