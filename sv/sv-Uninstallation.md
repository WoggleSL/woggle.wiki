# Avinstallera Woggle

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Uninstallation)

## Ta bort programmet

- Linux: radera `woggle`-binären (och `woggle.png`) där du packade upp den. Om du använde ScoutLink-installationsprogrammet, ta bort det som det installerade.
- Windows: radera `woggle.exe` och `woggle.ico`.

## Ta bort data

Från v2.0.0 har Woggle allt i egna `woggle`-mappar, så att radera dem rör inte Halloy. v1.1.0 och äldre delade `halloy`-mapparna med Halloy: om du också använder Halloy, radera bara de filer som hör till Woggle där.

### Historik, loggar och annan tillståndsdata

* Windows: `%AppData%\Roaming\woggle`
* Linux: `$XDG_DATA_HOME/woggle` eller `$HOME/.local/share/woggle`

### Konfiguration och teman

Konfiguration (inklusive dina egna tillägg till flagglistorna i `flags/`), ljud och teman:

* Windows: `%AppData%\woggle`
* Linux: `$XDG_CONFIG_HOME/woggle` eller `$HOME/.config/woggle`
