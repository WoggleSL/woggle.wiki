# Kommandorad

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Command-Line)

## Woggle

Woggle tar emot ett litet antal kommandoradsargument.

| Argument | Beskrivning |
| --- | --- |
| `--version`, `-V` | Skriv ut versionen och avsluta. Måste vara det första argumentet. |
| URL | Öppna en IRC- eller Woggle-URL. Se [URL Schemes](sv-URL-Schemes). |

Det finns ingen flagga `--help`, `-h` eller `-?`. Okända argument ignoreras och Woggle startar som vanligt.

Konfigurations- och datamappar ställs inte in med kommandoradsflaggor. Se [Portable Mode](sv-Portable-Mode).

### Exempel

```bash
woggle --version
woggle ircs://irc.libera.chat/#woggle
```

## Windows-installationsprogrammet

Windows-installationsprogrammet är byggt med [Inno Setup](https://jrsoftware.org/isinfo.php). Kör installationsprogrammet med `/HELP` eller `/?` för att lista dess kommandoradsalternativ.

Vanliga alternativ:

| Argument | Beskrivning |
| --- | --- |
| `/SILENT` | Dölj installationsguiden, men visa förloppsfönstret. |
| `/VERYSILENT` | Dölj både installationsguiden och förloppsfönstret. |
| `/DIR="C:\Apps\Woggle"` | Ange installationsmappen. Använd en absolut sökväg. |
| `/TASKS="desktopicon"` | Skapa en genväg på skrivbordet. |

Den fullständiga listan finns i [kommandoradsdokumentationen för Inno Setup](https://jrsoftware.org/ishelp/index.php?topic=setupcmdline).
