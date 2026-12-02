# Skrifttype

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Font)

Skrifttypeindstillinger for hele programmet.

> [!WARNING]
> Ændringer af skrifttypeindstillinger kræver en genstart af programmet, før de træder i kraft.

> [!NOTE]
> Hvis Woggle ikke kan indlæse den angivne skrifttype, bredde (stretch) og vægt (weight), kan en reserveskrifttype blive brugt.  Hvis skrifttypen ser forkert ud, så dobbelttjek familienavnet, og at skrifttypefamilien har den angivne bredde og vægt.

## `family`

Skrifttypefamilie, der skal bruges.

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

Skrifttypefamilie, der bruges til tekst med monospace-formatering og konfigurationseditoren. Hvis den ikke er sat, bruges `family`.

```toml
# Type: string
# Values: any string
# Default: not set

[font]
code = "SF Mono"
```

## `stretch`

Skrifttypens bredde (stretch).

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

Linjehøjde (relativ til skriftstørrelsen). Ændring af denne kræver også en genstart, før den træder i kraft.

```toml
# Type: number
# Values: any positive float
# Default: 1.3

[font]
line_height = 1.1
```

## `weight`

Skrifttypens vægt (weight).

```toml
# Type: string
# Values: "thin", "extra-light", "light", "normal", "medium", "semibold", "bold", "extra-bold", and "black"
# Default: "normal"

[font]
weight = "light"
```

## `bold_weight`

Vægt for fed skrift.  Hvis den ikke er sat, bruges skrifttypevægten tre trin over den almindelige skrifttypevægt (f.eks. skrifttypevægt `"light"` → fed vægt `"semibold"`).

```toml
# Type: string
# Values: "thin", "extra-light", "light", "normal", "medium", "semibold", "bold", "extra-bold", and "black"
# Default: not set

[font]
bold_weight = "semibold"
```

## `only_emojis_size`

Skriftstørrelse til beskeder, der kun indeholder emojis.  Hvis den ikke er sat, bruges den almindelige skriftstørrelse.

```toml
# Type: integer
# Values: any positive integer
# Default: not set

[font]
only_emojis_size = 18
```
