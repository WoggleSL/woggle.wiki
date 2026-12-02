# Kommandolinje

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Command-Line)

## Woggle

Woggle accepterer et lille sæt kommandolinjeargumenter.

| Argument | Beskrivelse |
| --- | --- |
| `--version`, `-V` | Udskriv versionen og afslut. Skal være det første argument. |
| URL | Åbn en IRC- eller Woggle-URL. Se [URL-skemaer](da-URL-Schemes). |

Der findes ikke noget `--help`-, `-h`- eller `-?`-flag. Ukendte argumenter ignoreres, og Woggle starter som normalt.

Konfigurations- og datamapper angives ikke med kommandolinjeflag. Se [Bærbar tilstand](da-Portable-Mode).

### Eksempler

```bash
woggle --version
woggle ircs://irc.libera.chat/#woggle
```

## Windows-installationsprogram

Windows-installationsprogrammet er bygget med [Inno Setup](https://jrsoftware.org/isinfo.php). Kør installationsprogrammet med `/HELP` eller `/?` for at få vist dets kommandolinjeindstillinger.

Almindelige indstillinger:

| Argument | Beskrivelse |
| --- | --- |
| `/SILENT` | Skjul installationsguiden, men vis installationens statusvindue. |
| `/VERYSILENT` | Skjul både installationsguiden og installationens statusvindue. |
| `/DIR="C:\Apps\Woggle"` | Angiv installationsmappen. Brug en absolut sti. |
| `/TASKS="desktopicon"` | Opret en genvej på skrivebordet. |

Se hele listen i [Inno Setups kommandolinjedokumentation](https://jrsoftware.org/ishelp/index.php?topic=setupcmdline).
