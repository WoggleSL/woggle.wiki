# Skrifttype

*Oversatt fra [engelsk](no-Font). Rediger gjerne på GitHub.*

Skriftinnstillinger for hele programmet.

> [!WARNING]
> Endringer i skriftinnstillingene krever at programmet startes på nytt.

> [!NOTE]
> Hvis Woggle ikke klarer å laste den angitte skrifttypen, bredden (stretch) og tykkelsen (weight), kan en reserveskrift brukes. Hvis skriften ser feil ut, sjekk familienavnet og at skriftfamilien har den angitte bredden og tykkelsen.

## `family`

Skriftfamilien som skal brukes.

```toml
# Type: string
# Values: any string
# Default: not set
#
# Note: With the default `iosevka-font` feature enabled, Woggle
# uses Iosevka Term by default. Without that feature, Woggle falls back
# to the system monospace font.

[font]
family = "Comic Mono"
```

## `code`

Skriftfamilien som skal brukes til tekst med fast bredde (monospace) og til konfigurasjonsredigereren. Hvis den ikke er satt, brukes `family`.

```toml
# Type: string
# Values: any string
# Default: not set

[font]
code = "SF Mono"
```

## `stretch`

Skriftbredde.

```toml
# Type: string
# Values: "ultra-condensed", "extra-condensed", "condensed", "semi-condensed", "normal", "semi-expanded", "expanded", "extra-expanded", and "ultra-expanded"
# Default: "normal"

[font]
stretch = "semi-condensed"
```

## `size`

Skriftstørrelse.

```toml
# Type: integer
# Values: any positive integer
# Default: 13

[font]
size = 13
```

## `line_height`

Linjehøyde (i forhold til skriftstørrelsen). Også denne endringen krever omstart for å tre i kraft.

```toml
# Type: number
# Values: any positive float
# Default: 1.3

[font]
line_height = 1.1
```

## `weight`

Skrifttykkelse.

```toml
# Type: string
# Values: "thin", "extra-light", "light", "normal", "medium", "semibold", "bold", "extra-bold", and "black"
# Default: "normal"

[font]
weight = "light"
```

## `bold_weight`

Tykkelse på fet skrift. Hvis den ikke er satt, brukes tykkelsen tre trinn over vanlig tykkelse (f.eks. tykkelsen `"light"` → fet tykkelse `"semibold"`).

```toml
# Type: string
# Values: "thin", "extra-light", "light", "normal", "medium", "semibold", "bold", "extra-bold", and "black"
# Default: not set

[font]
bold_weight = "semibold"
```

## `only_emojis_size`

Skriftstørrelse for meldinger som bare inneholder emojier. Hvis den ikke er satt, brukes vanlig skriftstørrelse.

```toml
# Type: integer
# Values: any positive integer
# Default: not set

[font]
only_emojis_size = 18
```
