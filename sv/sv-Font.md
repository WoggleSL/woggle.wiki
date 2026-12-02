# Teckensnitt

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Font)

Teckensnittsinställningar för hela programmet.

> [!WARNING]
> Ändringar av teckensnittsinställningar kräver att programmet startas om för att gälla.

> [!NOTE]
> Om Woggle inte kan läsa in angivet teckensnitt, stretch och vikt kan ett reservteckensnitt användas. Om teckensnittet ser fel ut, kontrollera familjenamnet och att teckensnittsfamiljen har angiven stretch och vikt.

## `family`

Teckensnittsfamilj att använda.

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

Teckensnittsfamilj för text med fast breddsteg (monospace) och konfigurationseditorn. Om den inte är satt används `family`.

```toml
# Type: string
# Values: any string
# Default: not set

[font]
code = "SF Mono"
```

## `stretch`

Teckensnittets stretch (bredd).

```toml
# Type: string
# Values: "ultra-condensed", "extra-condensed", "condensed", "semi-condensed", "normal", "semi-expanded", "expanded", "extra-expanded", and "ultra-expanded"
# Default: "normal"

[font]
stretch = "semi-condensed"
```

## `size`

Teckenstorlek.

```toml
# Type: integer
# Values: any positive integer
# Default: 13

[font]
size = 13
```

## `line_height`

Radhöjd (i förhållande till teckenstorleken). Även den här kräver omstart för att gälla.

```toml
# Type: number
# Values: any positive float
# Default: 1.3

[font]
line_height = 1.1
```

## `weight`

Teckensnittets vikt.

```toml
# Type: string
# Values: "thin", "extra-light", "light", "normal", "medium", "semibold", "bold", "extra-bold", and "black"
# Default: "normal"

[font]
weight = "light"
```

## `bold_weight`

Vikt för fetstil. Om den inte är satt används vikten tre steg över den vanliga vikten (t.ex. blir vikten `"light"` fetstilsvikten `"semibold"`).

```toml
# Type: string
# Values: "thin", "extra-light", "light", "normal", "medium", "semibold", "bold", "extra-bold", and "black"
# Default: not set

[font]
bold_weight = "semibold"
```

## `only_emojis_size`

Teckenstorlek för meddelanden som bara innehåller emojis. Om den inte är satt används den vanliga teckenstorleken.

```toml
# Type: integer
# Values: any positive integer
# Default: not set

[font]
only_emojis_size = 18
```
