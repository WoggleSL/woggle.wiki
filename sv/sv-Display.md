# Visning

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Display)

Visningsinställningar för Woggle.

## `direction_arrows`

Ändra pilarna som används för riktade meddelanden som join, part, quit, kick och CTCP-meddelanden.

### `left`

Pil som visas för händelser som pekar åt vänster.

```toml
# Type: string
# Values: any string
# Default: "←"

[display]
direction_arrows = { left = "<" }
```

### `right`

Pil som visas för händelser som pekar åt höger.

```toml
# Type: string
# Values: any string
# Default: "→"

[display]
direction_arrows = { right = ">" }
```

## `truncation_character`

Ändra tecknet som visar att ett nick har kortats av.

```toml
# Type: character
# Values: any character
# Default: "…"

[display]
truncation_character = '-'
```

## `decode_urls`

Om URL:er i meddelanden ska avkodas automatiskt. Annars visas URL:erna
precis som de skickades. T.ex. visas `https://bücher.de` som `https://bücher.de` när det är på, och
`https://ja.wikipedia.org/wiki/%E9%87%8D%E9%9F%B3%E3%83%86%E3%83%88`
visas som `https://ja.wikipedia.org/wiki/重音テト`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[display]
decode_urls = false
```

## `nickname`

Metadata som tas med när användarnas nick visas i meddelandebuffertar.

```toml
# Type: array of strings
# Values: "display-name", "pronouns", "color"
# Default: ["display-name"]

[display]
nickname = ["display-name"]
```

Exempel:

```toml
[display]
nickname = ["display-name", "pronouns"]
```

Det visas så här:
- `["display-name"]` -> `Casper (casperstorm)` när visningsnamn (`Casper`) är satt, annars `casperstorm`
- `["pronouns"]` -> `casperstorm (he/him)` när pronomen är satta, annars `casperstorm`
- `["display-name", "pronouns"]` -> `Casper (casperstorm, he/him)`, där saknad metadata utelämnas
- `["display-name"]` -> `Casper (casperstorm)` när visningsnamn (`Casper`) är satt, med den textfärg som användarens metadata anger

> [!NOTE]
> Hur du ställer in dina egna metadatavärden står under [`servers.<name>.metadata`](sv-Servers#metadata).
>
> Hur du ställer in prenumerationer på metadatanycklar står under [`metadata`](sv-Metadata).

## `nicklist_nickname`

Metadata som tas med när användarnas nick visas i nicklistan.

```toml
# Type: array of strings
# Values: "display-name", "pronouns", "color"
# Default: ["display-name"]

[display]
nicklist_nickname = ["display-name"]
```

> [!NOTE]
> Hur du ställer in dina egna metadatavärden står under [`servers.<name>.metadata`](sv-Servers#metadata).
>
> Hur du ställer in prenumerationer på metadatanycklar står under [`metadata`](sv-Metadata).

## `adapt_metadata_colors`

Om metadatafärger ska anpassas till det valda temat (gäller bara om `"color"` har angetts för [`nickname`](#nickname) eller [`nicklist_nickname`](#nicklist_nickname)). Färgerna ändras från det användaren angett som sin färgmetadata för att de ska vara läsbara och passa bättre in i det valda temat. Om värdet är `"illegible"` ändras bara färger som bedöms vara oläsliga.

```toml
# Type: string
# Values: "all", "illegible", "none"
# Default: "all"

[display]
adapt_metadata_colors = "illegible"
```

> [!NOTE]
> Hur du ställer in dina egna metadatavärden står under [`servers.<name>.metadata`](sv-Servers#metadata).
>
> Hur du ställer in prenumerationer på metadatanycklar står under [`metadata`](sv-Metadata).
