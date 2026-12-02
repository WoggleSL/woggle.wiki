# Kommandolinje

*Oversatt fra [engelsk](no-Command-Line). Rediger gjerne på GitHub.*

## Woggle

Woggle godtar noen få kommandolinjeargumenter.

| Argument | Beskrivelse |
| --- | --- |
| `--version`, `-V` | Skriv ut versjonen og avslutt. Må være det første argumentet. |
| URL | Åpne en IRC- eller Woggle-URL. Se [URL-skjemaer](no-URL-Schemes). |

Det finnes ikke noe `--help`-, `-h`- eller `-?`-flagg. Ukjente argumenter ignoreres, og Woggle starter som vanlig.

Konfigurasjons- og datamapper settes ikke med kommandolinjeflagg. Se [Portabel modus](no-Portable-Mode).

### Eksempler

```bash
woggle --version
woggle ircs://irc.libera.chat/#woggle
```

## Windows-installasjonsprogram

Windows-installasjonsprogrammet er bygget med [Inno Setup](https://jrsoftware.org/isinfo.php). Kjør installasjonsprogrammet med `/HELP` eller `/?` for å liste kommandolinjevalgene.

Vanlige valg:

| Argument | Beskrivelse |
| --- | --- |
| `/SILENT` | Skjul installasjonsveiviseren, men vis fremdriftsvinduet. |
| `/VERYSILENT` | Skjul både installasjonsveiviseren og fremdriftsvinduet. |
| `/DIR="C:\Apps\Woggle"` | Sett installasjonsmappen. Bruk en absolutt sti. |
| `/TASKS="desktopicon"` | Lag en snarvei på skrivebordet. |

For hele listen, se [dokumentasjonen for kommandolinjen i Inno Setup](https://jrsoftware.org/ishelp/index.php?topic=setupcmdline).
