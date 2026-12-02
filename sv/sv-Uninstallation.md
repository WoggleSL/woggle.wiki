# Avinstallera Woggle

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Uninstallation)

## Ta bort programmet

- Linux: radera `woggle`-binären (och `woggle.png`) där du packade upp den. Om du använde ScoutLink-installationsprogrammet, ta bort det som det installerade.
- Windows: radera `woggle.exe` och `woggle.ico`.

## Ta bort data

Woggle delar mappar med Halloy. Om du också använder Halloy, radera bara de filer som hör till Woggle.

### Historik, loggar och annan tillståndsdata

* Windows: `%AppData%\Roaming\halloy`
* Linux: `$XDG_DATA_HOME/halloy` eller `$HOME/.local/share/halloy`

### Konfiguration och teman

Konfiguration (inklusive dina egna tillägg till flagglistorna i `flags/`), ljud och teman:

* Windows: `%AppData%\halloy`
* Linux: `$XDG_CONFIG_HOME/halloy` eller `$HOME/.config/halloy`
