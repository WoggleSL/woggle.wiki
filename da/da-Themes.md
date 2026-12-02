# Temaer

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Themes)

Temaindstillinger for Woggle.

## `theme`

> [!WARNING]
> `theme` er en rodnøgle, så den skal stå før alle sektioner.

Angiv navnet/navnene på det/de tema(er), der skal bruges. Temaet skal svare til en fil i mappen `themes` i din Woggle-[konfigurationsmappe](da-Configuration#mappe). Standardtemaet i Woggle er [Ferra](https://github.com/casperstorm/ferra/).

Når flere temaer er angivet, vælger Woggle tilfældigt ét hver gang programmet starter. Når et dynamisk tema bruges, matcher Woggle operativsystemets udseende.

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

Find temaer til Woggle lavet af fællesskabet på [https://themes.halloy.chat](https://themes.halloy.chat).

Vil du lave dit eget tema? Se guiden [Egne temaer](da-Custom-Themes)
