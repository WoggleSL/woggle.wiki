# Avinstallere Woggle

Denne siden er en oversettelse. Hjelp til å forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/no-Uninstallation)

## Fjern programmet

- Linux: slett `woggle`-binærfilen (og `woggle.png`) der du pakket den ut. Hvis du brukte ScoutLink-installasjonsprogrammet, fjern det det installerte.
- Windows: slett `woggle.exe` og `woggle.ico`.

## Fjern data

Fra v2.0.0 har Woggle alt i egne `woggle`-mapper, så å slette dem rører ikke Halloy. v1.1.0 og eldre delte `halloy`-mappene med Halloy: bruker du også Halloy, slett bare filene som hører til Woggle der.

### Historikk, logger og andre tilstandsdata

* Windows: `%AppData%\Roaming\woggle`
* Linux: `$XDG_DATA_HOME/woggle` eller `$HOME/.local/share/woggle`

### Konfigurasjon og temaer

Konfigurasjon (inkludert egne tillegg til flaggelistene i `flags/`), lyder og temaer:

* Windows: `%AppData%\woggle`
* Linux: `$XDG_CONFIG_HOME/woggle` eller `$HOME/.config/woggle`
