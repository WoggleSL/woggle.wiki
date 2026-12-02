# Visning

*Oversatt fra [engelsk](no-Display). Rediger gjerne på GitHub.*

Visningsinnstillinger for Woggle.

## `direction_arrows`

Tilpass pilene som brukes for meldinger med retning, som join, part, quit, kick og CTCP-meldinger.

### `left`

Pilen som vises for hendelser som peker til venstre.

```toml
# Type: string
# Values: any string
# Default: "←"

[display]
direction_arrows = { left = "<" }
```

### `right`

Pilen som vises for hendelser som peker til høyre.

```toml
# Type: string
# Values: any string
# Default: "→"

[display]
direction_arrows = { right = ">" }
```

## `truncation_character`

Tilpass tegnet som viser at en nick er avkortet.

```toml
# Type: character
# Values: any character
# Default: "…"

[display]
truncation_character = '-'
```

## `decode_urls`

Om URL-er i meldinger skal dekodes automatisk. Ellers vises URL-ene
nøyaktig slik de ble sendt. F.eks. når dette er på, vises `https://bücher.de` som `https://bücher.de`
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

Metadata som tas med når brukernicker vises i meldingsbuffere.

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

Dette vises slik:
- `["display-name"]` -> `Casper (casperstorm)` når visningsnavnet (`Casper`) er satt, ellers `casperstorm`
- `["pronouns"]` -> `casperstorm (he/him)` når pronomen er satt, ellers `casperstorm`
- `["display-name", "pronouns"]` -> `Casper (casperstorm, he/him)`, uten metadata som mangler
- `["display-name"]` -> `Casper (casperstorm)` når visningsnavnet (`Casper`) er satt, med tekstfarge slik brukerens metadata angir

> [!NOTE]
> For å sette opp dine egne metadataverdier, se [`servers.<name>.metadata`](no-Servers#metadata).
>
> For å sette opp abonnement på metadatanøkler, se [`metadata`](no-Metadata).

## `nicklist_nickname`

Metadata som tas med når brukernicker vises i nikklisten.

```toml
# Type: array of strings
# Values: "display-name", "pronouns", "color"
# Default: ["display-name"]

[display]
nicklist_nickname = ["display-name"]
```

> [!NOTE]
> For å sette opp dine egne metadataverdier, se [`servers.<name>.metadata`](no-Servers#metadata).
>
> For å sette opp abonnement på metadatanøkler, se [`metadata`](no-Metadata).

## `adapt_metadata_colors`

Om metadatafarger skal tilpasses det valgte temaet (gjelder bare hvis `"color"` er angitt for [`nickname`](#nickname) eller [`nicklist_nickname`](#nicklist_nickname)). Endrer fargene fra det brukeren har satt som fargemetadata, for å sikre lesbarhet og la dem passe bedre inn i det valgte temaet. Hvis den er satt til `"illegible"`, endres bare farger som er vurdert til å være uleselige.

```toml
# Type: string
# Values: "all", "illegible", "none"
# Default: "all"

[display]
adapt_metadata_colors = "illegible"
```

> [!NOTE]
> For å sette opp dine egne metadataverdier, se [`servers.<name>.metadata`](no-Servers#metadata).
>
> For å sette opp abonnement på metadatanøkler, se [`metadata`](no-Metadata).
