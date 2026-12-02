# Teman

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Themes)

Temainställningar för Woggle.

## `theme`

> [!WARNING]
> `theme` är en rotnyckel, så den måste stå före alla sektioner.

Ange namnet på temat/temana som ska användas. Temat måste motsvara en fil i mappen `themes` i Woggles [konfigurationsmapp](sv-Configuration#mapp). Standardtemat i Woggle är [Ferra](https://github.com/casperstorm/ferra/).

När flera teman anges väljer Woggle ett slumpmässigt varje gång programmet startar. När ett dynamiskt tema används anpassar sig Woggle efter operativsystemets utseende.

```toml
# Type: string, array of strings, or object
# Values: `"<string>"`, `["<string>", "<string>"]`, `{ light = "<string>", dark = "<string>" }`, `{ light = ["<string>", "<string>"], dark = ["<string>", "<string>"] }`
# Default: `"ferra"`

# Static single
theme = "ferra"
# Static multiple (random selection)
theme = ["ferra", "booberry"]
# Dynamic single
theme = { light = "ferra-light", dark = "ferra" }
# Dynamic multiple (random selection)
theme = { light = ["ferra-light", "booberry-light"], dark = ["ferra", "booberry"] }
```

Hitta teman som communityn har skapat för Woggle på [https://themes.halloy.chat](https://themes.halloy.chat).

Vill du skapa ett eget tema? Se guiden [Egna teman](sv-Custom-Themes)
