# Tekstformatering

*Oversatt fra [engelsk](no-Text-Formatting). Rediger gjerne på GitHub.*

Tekst kan formateres i Woggle med kommandoen `/format` (eller `/f`).

## Attributter

Under er en tabell over støttede tekstattributter.

| Handling              | Markdown                | Token                     |
| --------------------- | ----------------------- | ------------------------- |
| _Kursiv_              | `_italic text_`         | `$iitalic text$i`         |
| **Fet**               | `__bold text__`         | `$bbold text$b`           |
| **_Kursiv og fet_**   | `___italic and bold___` | `$b$iitalic and bold$i$b` |
| ~~Gjennomstreking~~   | `~~strikethrough~~`     | `$sstrikethrough$s`       |
| Understreking         | -                       | `$uunderline$u`           |
| Kode                  | `` `code` ``            | `$mcode$m`                |
| Spoiler               | `\|\|spoiler\|\|`       | -                         |
| Lenke[^1]             | `<url>`                 | -                         |

Markdown-formateringstegn kan escapes med `\`, men skråstreker alene trenger ikke escapes.

Eksempel

```
/format __this is bold__ $iand this is italic$i and \*this is escaped\*
```

Vises slik:

> **this is bold** _and this is italic_ and \*this is escaped\*

## Farge

| Handling                      | Token   |
| ----------------------------- | ------- |
| Tekstfarge (fg)               | `$c0`   |
| Tekst og bakgrunn (fg og bg)  | `$c0,1` |
| Avslutt farge                 | `$c`    |

Tallet ved siden av `$c`-tokenet angir fargen. For en fullstendig liste over alle tall, se [dokumentasjonen på ircdocs.horse](https://modern.ircdocs.horse/formatting#colors-16-98). Under er de første fargene, 00 til 15, definert og gitt alias for enkelhets skyld.

Farger

<span style="display:inline-block;width:12px;height:12px;background-color:#ffffff;"></span> - 00 - white  
<span style="display:inline-block;width:12px;height:12px;background-color:#000000;"></span> - 01 - black  
<span style="display:inline-block;width:12px;height:12px;background-color:#00007f;"></span> - 02 - blue  
<span style="display:inline-block;width:12px;height:12px;background-color:#009300;"></span> - 03 - green  
<span style="display:inline-block;width:12px;height:12px;background-color:#ff0000;"></span> - 04 - red  
<span style="display:inline-block;width:12px;height:12px;background-color:#7f0000;"></span> - 05 - brown  
<span style="display:inline-block;width:12px;height:12px;background-color:#9c009c;"></span> - 06 - magenta  
<span style="display:inline-block;width:12px;height:12px;background-color:#fc7f00;"></span> - 07 - orange  
<span style="display:inline-block;width:12px;height:12px;background-color:#ffff00;"></span> - 08 - yellow  
<span style="display:inline-block;width:12px;height:12px;background-color:#00fc00;"></span> - 09 - lightgreen  
<span style="display:inline-block;width:12px;height:12px;background-color:#009393;"></span> - 10 - cyan  
<span style="display:inline-block;width:12px;height:12px;background-color:#00ffff;"></span> - 11 - lightcyan  
<span style="display:inline-block;width:12px;height:12px;background-color:#0000fc;"></span> - 12 - lightblue  
<span style="display:inline-block;width:12px;height:12px;background-color:#ff00ff;"></span> - 13 - pink  
<span style="display:inline-block;width:12px;height:12px;background-color:#7f7f7f;"></span> - 14 - grey  
<span style="display:inline-block;width:12px;height:12px;background-color:#d2d2d2;"></span> - 15 - lightgrey

Fargene som vises her er standardfargene. De kan tilpasses med et [tema](no-Themes).

Eksempel

```
/format $cred,lightgreenfoobar$c
/format $c04,09foobar$c
```

Begge vises slik:

<span style="display: inline-block; background-color: #00fc00; color: #ff0000;">
  foobar
</span>

## Tilbakestill

Når du bruker token-basert formatering, tilbakestiller tokenet `$r` formateringen til vanlig tekst (altså fjerner all aktiv formatering fra der det står og ut meldingen). For eksempel

```
/format testing $i$bbold-italic$r then not
```

vises slik

> testing **_bold-italic_** then not

## Konfigurasjon

Som standard formaterer Woggle bare tekst når du bruker kommandoen `/format`. Dette kan endres med innstillingen `auto_format`:

```toml
[buffer.text_input]
auto_format = "disabled" | "markdown" | "all"
```

Token-basert formatering er med i `"all"`, i tillegg til Markdown-formatering, og gir understreking og fargeformatering som `"markdown"` ikke har.

Når `auto_format` er slått på, kan det slås av for en enkelt melding med kommandoen `/plain`.

[^1]: Teksten mellom lenkeparentesene `<` og `>` formateres ikke av Woggle (f.eks. vil ikke `_` starte eller stoppe kursiv). Om teksten inni tolkes som en URL, avhenger av klienten som viser den.
