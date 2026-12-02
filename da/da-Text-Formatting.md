# Tekstformatering

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Text-Formatting)

Tekst kan formateres i Woggle med kommandoen `/format` (eller `/f`).

## Attributter

Herunder er en tabel med de understøttede tekstattributter.

| Handling              | Markdown                | Token                     |
| --------------------- | ----------------------- | ------------------------- |
| _Kursiv_              | `_italic text_`         | `$iitalic text$i`         |
| **Fed**               | `__bold text__`         | `$bbold text$b`           |
| **_Kursiv og fed_**   | `___italic and bold___` | `$b$iitalic and bold$i$b` |
| ~~Gennemstreget~~     | `~~strikethrough~~`     | `$sstrikethrough$s`       |
| Understreget          | -                       | `$uunderline$u`           |
| Kode                  | `` `code` ``            | `$mcode$m`                |
| Spoiler               | `\|\|spoiler\|\|`       | -                         |
| Link[^1]              | `<url>`                 | -                         |

Markdown-formateringstegn kan escapes med `\`, men omvendte skråstreger alene behøver ikke at escapes.

Eksempel

```
/format __this is bold__ $iand this is italic$i and \*this is escaped\*
```

Giver følgende resultat:

> **this is bold** _and this is italic_ and \*this is escaped\*

## Farve

| Handling                      | Token   |
| ----------------------------- | ------- |
| Tekstfarve (fg)               | `$c0`   |
| Tekst og baggrund (fg & bg)   | `$c0,1` |
| Afslut farve                  | `$c`    |

Tallet ved siden af tokenet `$c` angiver farven. En fuldstændig liste over alle tal findes i denne [ircdocs.horse-dokumentation](https://modern.ircdocs.horse/formatting#colors-16-98). Herunder er de første farver, 00 til 15, defineret og har fået aliasser for nemheds skyld.

Farver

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

De viste farver er standardfarverne.  De kan tilpasses med et [tema](da-Themes).

Eksempel

```
/format $cred,lightgreenfoobar$c
/format $c04,09foobar$c
```

Begge giver følgende resultat:

<span style="display: inline-block; background-color: #00fc00; color: #ff0000;">
  foobar
</span>

## Nulstil

Når der bruges token-baseret formatering, nulstiller tokenet `$r` formateringen tilbage til almindelig tekst (dvs. fjerner al aktiv formatering fra dér, hvor det står, til slutningen af beskeden).  For eksempel

```
/format testing $i$bbold-italic$r then not
```

vises som

> testing **_bold-italic_** then not

## Konfiguration

Som standard formaterer Woggle kun tekst, når kommandoen `/format` bruges. Det kan dog ændres med konfigurationsindstillingen `auto_format`:

```toml
[buffer.text_input]
auto_format = "disabled" | "markdown" | "all"
```

Token-baseret formatering er inkluderet i `"all"` ud over Markdown-formatering, som giver understregning og farveformatering, som `"markdown"` ikke gør.

Når `auto_format` er aktiveret, kan den deaktiveres for en enkelt besked med kommandoen `/plain`.

[^1]: Teksten inde i linkparenteserne `<` og `>` formateres ikke af Woggle (f.eks. starter/stopper `_` ikke kursiv).  Om den indre tekst fortolkes som en URL eller ej, afgøres dog af den klient, der viser den.
