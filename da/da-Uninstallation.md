# Afinstaller Woggle

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Uninstallation)

## Fjern programmet

- Linux: slet `woggle`-binæren (og `woggle.png`) der, hvor du pakkede den ud. Hvis du brugte ScoutLink-installeren, så fjern det, den installerede.
- Windows: slet `woggle.exe` og `woggle.ico`.

## Fjern data

Fra v1.2.0 har Woggle alt i sine egne `woggle`-mapper, så at slette dem rører ikke Halloy. v1.1.0 og ældre delte `halloy`-mapperne med Halloy: bruger du også Halloy, så slet kun de filer, der hører til Woggle dér.

### Historik, logs og andre tilstandsdata

* Windows: `%AppData%\Roaming\woggle`
* Linux: `$XDG_DATA_HOME/woggle` eller `$HOME/.local/share/woggle`

### Konfiguration og temaer

Konfiguration (inklusive dine egne tilføjelser til flaglisterne i `flags/`), lyde og temaer:

* Windows: `%AppData%\woggle`
* Linux: `$XDG_CONFIG_HOME/woggle` eller `$HOME/.config/woggle`
