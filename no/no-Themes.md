# Temaer

*Oversatt fra [engelsk](no-Themes). Rediger gjerne på GitHub.*

Temainnstillinger for Woggle.

## `theme`

> [!WARNING]
> `theme` er en rotnøkkel, så den må stå før alle seksjoner.

Angi navnet på temaet eller temaene som skal brukes. Temaet må tilsvare en fil i mappen `themes` i Woggles [konfigurasjonsmappe](no-Configuration#mappe). Standardtemaet i Woggle er [Ferra](https://github.com/casperstorm/ferra/).

Hvis du angir flere temaer, velger Woggle ett tilfeldig hver gang programmet starter. Når et dynamisk tema brukes, følger Woggle utseendet til operativsystemet.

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

Finn temaer laget av fellesskapet til Woggle på [https://themes.halloy.chat](https://themes.halloy.chat).

Vil du lage ditt eget tema? Se guiden [Egne temaer](no-Custom-Themes).
