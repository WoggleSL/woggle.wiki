# Afinstaller Woggle

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Uninstallation)

## Fjern programmet

- Linux: slet `woggle`-binæren (og `woggle.png`) der, hvor du pakkede den ud. Hvis du brugte ScoutLink-installeren, så fjern det, den installerede.
- Windows: slet `woggle.exe` og `woggle.ico`.

## Fjern data

Woggle deler mapper med Halloy. Hvis du også bruger Halloy, så slet kun de filer, der hører til Woggle.

### Historik, logs og andre tilstandsdata

* Windows: `%AppData%\Roaming\halloy`
* Linux: `$XDG_DATA_HOME/halloy` eller `$HOME/.local/share/halloy`

### Konfiguration og temaer

Konfiguration (inklusive dine egne tilføjelser til flaglisterne i `flags/`), lyde og temaer:

* Windows: `%AppData%\halloy`
* Linux: `$XDG_CONFIG_HOME/halloy` eller `$HOME/.config/halloy`
