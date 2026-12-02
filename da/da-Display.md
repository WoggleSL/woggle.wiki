# Visning

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Display)

Visningsindstillinger for Woggle.

## `direction_arrows`

Tilpas de pile, der bruges til retningsbestemte beskeder som join, part, quit, kick og CTCP-beskeder.

### `left`

Pil, der vises ved venstrevendte hændelser.

```toml
# Type: string
# Values: any string
# Default: "←"

[display]
direction_arrows = { left = "<" }
```

### `right`

Pil, der vises ved højrevendte hændelser.

```toml
# Type: string
# Values: any string
# Default: "→"

[display]
direction_arrows = { right = ">" }
```

## `truncation_character`

Tilpas det tegn, der angiver, at et nick er blevet afkortet.

```toml
# Type: character
# Values: any character
# Default: "…"

[display]
truncation_character = '-'
```

## `decode_urls`

Om URL'er i beskeder automatisk skal afkodes; ellers vises URL'erne præcis, som de blev sendt.  F.eks. vises med aktiveret `https://bücher.de` som `https://bücher.de`
`https://ja.wikipedia.org/wiki/%E9%87%8D%E9%9F%B3%E3%83%86%E3%83%88`
vises som `https://ja.wikipedia.org/wiki/重音テト`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[display]
decode_urls = false
```

## `nickname`

Metadata, der medtages, når brugernes nicks vises i beskedbuffere.

```toml
# Type: array of strings
# Values: "display-name", "pronouns", "color"
# Default: ["display-name"]

[display]
nickname = ["display-name"]
```

Eksempler:

```toml
[display]
nickname = ["display-name", "pronouns"]
```

Det vises sådan her:
- `["display-name"]` -> `Casper (casperstorm)`, når visningsnavnet (`Casper`) er sat, ellers `casperstorm`
- `["pronouns"]` -> `casperstorm (he/him)`, når pronomener er sat, ellers `casperstorm`
- `["display-name", "pronouns"]` -> `Casper (casperstorm, he/him)`, hvor manglende metadata udelades
- `["display-name"]` -> `Casper (casperstorm)`, når visningsnavnet (`Casper`) er sat, med den tekstfarve, brugerens metadata angiver

> [!NOTE]
> Se [`servers.<name>.metadata`](da-Servers#metadata) for at konfigurere dine egne metadataværdier.
>
> Se [`metadata`](da-Metadata) for at konfigurere abonnementer på metadatanøgler.

## `nicklist_nickname`

Metadata, der medtages, når brugernes nicks vises i niklisten.

```toml
# Type: array of strings
# Values: "display-name", "pronouns", "color"
# Default: ["display-name"]

[display]
nicklist_nickname = ["display-name"]
```

> [!NOTE]
> Se [`servers.<name>.metadata`](da-Servers#metadata) for at konfigurere dine egne metadataværdier.
>
> Se [`metadata`](da-Metadata) for at konfigurere abonnementer på metadatanøgler.

## `adapt_metadata_colors`

Om metadatafarver skal tilpasses det konfigurerede tema (gælder kun, hvis `"color"` er angivet for [`nickname`](#nickname) eller [`nicklist_nickname`](#nicklist_nickname)).  Ændrer farver fra det, brugeren har angivet som sin farvemetadata, så de er læselige og passer bedre til det konfigurerede tema. Hvis den er sat til `"illegible"`, ændres kun farver, der vurderes ikke at være læselige.

```toml
# Type: string
# Values: "all", "illegible", "none"
# Default: "all"

[display]
adapt_metadata_colors = "illegible"
```

> [!NOTE]
> Se [`servers.<name>.metadata`](da-Servers#metadata) for at konfigurere dine egne metadataværdier.
>
> Se [`metadata`](da-Metadata) for at konfigurere abonnementer på metadatanøgler.
