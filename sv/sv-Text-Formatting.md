# Textformatering

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Text-Formatting)

Text kan formateras i Woggle med kommandot `/format` (eller `/f`).

## Attribut

Nedan finns en tabell med de textattribut som stöds.

| Åtgärd                | Markdown                | Token                     |
| --------------------- | ----------------------- | ------------------------- |
| _Kursiv_              | `_italic text_`         | `$iitalic text$i`         |
| **Fet**               | `__bold text__`         | `$bbold text$b`           |
| **_Kursiv och fet_**  | `___italic and bold___` | `$b$iitalic and bold$i$b` |
| ~~Genomstruken~~      | `~~strikethrough~~`     | `$sstrikethrough$s`       |
| Understruken          | -                       | `$uunderline$u`           |
| Kod                   | `` `code` ``            | `$mcode$m`                |
| Spoiler               | `\|\|spoiler\|\|`       | -                         |
| Länk[^1]              | `<url>`                 | -                         |

Markdowns formateringstecken kan skrivas med escape med `\`, men omvänt snedstreck för sig behöver inte escape.

Exempel

```
/format __this is bold__ $iand this is italic$i and \*this is escaped\*
```

Ger följande resultat:

> **this is bold** _and this is italic_ and \*this is escaped\*

## Färg

| Åtgärd                        | Token   |
| ----------------------------- | ------- |
| Textfärg (fg)                 | `$c0`   |
| Text och bakgrund (fg & bg)   | `$c0,1` |
| Avsluta färg                  | `$c`    |

Numret bredvid `$c`-token anger färgen. En fullständig lista över alla nummer finns i [dokumentationen på ircdocs.horse](https://modern.ircdocs.horse/formatting#colors-16-98). Nedan är de första färgerna 00 till 15 definierade och har fått alias för enkelhets skull.

Färger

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

Färgerna som visas här är standardfärgerna. De kan anpassas med [tema](sv-Themes).

Exempel

```
/format $cred,lightgreenfoobar$c
/format $c04,09foobar$c
```

Båda ger följande resultat:

<span style="display: inline-block; background-color: #00fc00; color: #ff0000;">
  foobar
</span>

## Återställ

När du använder tokenbaserad formatering återställer token `$r` formateringen till vanlig text (alltså tar bort all aktiv formatering från den punkten till slutet av meddelandet). Till exempel

```
/format testing $i$bbold-italic$r then not
```

ger

> testing **_bold-italic_** then not

## Konfiguration

Som standard formaterar Woggle bara text när du använder kommandot `/format`. Det kan ändras med konfigurationsalternativet `auto_format`:

```toml
[buffer.text_input]
auto_format = "disabled" | "markdown" | "all"
```

Tokenbaserad formatering ingår i `"all"`, utöver Markdown-formatering, vilket ger understrykning och färgformatering som `"markdown"` inte har.

När `auto_format` är på kan det stängas av för ett enskilt meddelande med kommandot `/plain`.

[^1]: Texten inuti länkens vinkelparenteser `<` och `>` formateras inte av Woggle (t.ex. startar eller stoppar `_` inte kursiv stil). Om den inre texten tolkas som en URL eller inte beror dock på klienten som visar den.
