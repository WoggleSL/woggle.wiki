# Sidopanel

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Sidebar)

Inställningar för sidopanelen i Woggle.

## `primary_font_size`

Ställ in teckenstorleken som används för titlar på servrar och interna buffertar. Om den inte är satt används [`sidebar.secondary_font_size`](sv-Sidebar#secondary_font_size).

```toml
# Type: integer
# Values: any positive integer or not set
# Default: not set

[sidebar]
primary_font_size = 12
```

## `primary_icon`

Ställ in hur ikonen visas för servrar och interna buffertar.

```toml
# Type: integer or string
# Values: any positive integer or "hidden"
# Default: 12

[sidebar]
primary_icon = 12
```

Dölj ikoner för servrar och interna buffertar:

```toml
[sidebar]
primary_icon = "hidden"
```

## `secondary_font_size`

Ställ in teckenstorleken som används för buffertar i sidopanelen. Om den inte är satt används [`font.size`](sv-Font#size).

```toml
# Type: integer
# Values: any positive integer or not set
# Default: not set

[sidebar]
secondary_font_size = 12
```

## `position`

Sidopanelens placering i programfönstret.

```toml
# Type: string
# Values: "left", "top", "right", "bottom"
# Default: "left"

[sidebar]
position = "left"
```

## `max_width`

Ange sidopanelens största bredd i pixlar. Används bara om `position` är `"left"` eller `"right"`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[sidebar]
max_width = 200
```

## `user_menu`

Visa eller dölj knappen för användarmenyn i sidopanelen.

```toml
# Type: bool
# Values: true, false
# Default: true

[sidebar.user_menu]
enabled = true
```

## `collapse_button`

Visa eller dölj knappen som fäller ut och ihop en servers kanaler och
queries. Servrar kan fortfarande fällas ut eller ihop från sin snabbmeny
när knappen är dold.

```toml
# Type: bool
# Values: true, false
# Default: true

[sidebar.collapse_button]
enabled = true
```

## `order_by`

I vilken ordning servrar listas i sidopanelen.

- `"config"`: Samma ordning som i konfigurationsfilen.
- `"alpha"`: Alfabetisk ordning utan hänsyn till skiftläge.

```toml
# Type: string
# Values: "alpha", "config"
# Default: "alpha"

[sidebar]
order_by = "config"
```

## `order_channels_by`

Ordning för kanaler som listas i sidopanelen.

- `"name"`: Sortera kanaler bara efter namn, utan hänsyn till kanaltyper (kanalprefix, t.ex. `#` och `##`).
- `"name-and-prefix"`: Sortera kanaler efter namn inklusive kanaltyper.
- `"config"`: Sortera kanaler i den ordning de står i serverns `channels`-lista.
  Kanaler som inte finns i listan hamnar sist, sorterade med standardsorteringen (`"name"`).

```toml
# Type: string
# Values: "name", "name-and-prefix", "config"
# Default: "name"

[sidebar]
order_channels_by = "config"

# Example: When using "config", channels appear in this exact order:
[servers.liberachat]
channels = ["#rust", "#woggle", "#woggle-test"]
# Result: #rust → #woggle → #woggle-test → (any other channels are sorted by "name")
```

<a name="internal-buffers"></a>
## `internal_buffers`

Ställ in vilka interna buffertar som visas i sidopanelen och om de
placeras före eller efter IRC-servrarna.

```toml
# Type: table
# Values: `position`, `buffers`, and `mute`
# Default: `{ position = "after-servers", buffers = [] }`

[sidebar.internal_buffers]
position = "after-servers"
buffers = ["logs", "highlights"]
```

### `position`

Styr om interna buffertar visas före eller efter IRC-servrarna i sidopanelen.

```toml
# Type: string
# Values: "before-servers", "after-servers"
# Default: "after-servers"

[sidebar.internal_buffers]
position = "before-servers"
```

### `buffers`

Interna buffertar som visas i sidopanelen.

```toml
# Type: array of strings
# Values: "channel-discovery", "channel-monitor", "config-editor", "file-transfers", "highlights", "logs", "search"
# Default: []

[sidebar.internal_buffers]
buffers = ["highlights", "logs"]
```

### `mute`

Styr vilka interna buffertar som är tystade (dolda från sidopanelen när de inte har någon indikator för oläst meddelande/highlight).

```toml
# Type: array
# Values: `highlights`, `logs`
# Default: []

[sidebar.internal_buffers]
mute = ["logs"]
```

## `channel_name_casing`

Ändra skiftläget på kanalnamn i kanalposterna i sidopanelen.

```toml
# Type: string (optional)
# Values: "lowercase"
# Default: not set (channel name displayed as-is)

[sidebar]
channel_name_casing = "lowercase"
```

## `scrollbar`

Rullningslist i sidopanelen

### `hidden`

Om rullningslisten är dold.

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.scrollbar]
hidden = true
```

### `width`

Rullningslistens bredd.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[sidebar.scrollbar]
width = 5
```

### `scroller_width`

Bredden på rullningslistens skjutreglage.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[sidebar.scrollbar]
scroller_width = 5
```

## `unread_indicator`

Stil för indikatorn för olästa meddelanden i en buffert.

### `title`

Ändrar buffertens titelfärg när det finns olästa meddelanden

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.unread_indicator]
title = false
```

### `icon`

Ändrar ikonen som visas när det finns olästa meddelanden. Använd `"none"` för att stänga av.

| Namn         | Ikon                                                                                              |
| ------------ | :-----------------------------------------------------------------------------------------------: |
| dot          | <img src="images/unread-indicators/fontawesome-circle.svg" alt="dot" width="12" height="12">                |
| circle-empty | <img src="images/unread-indicators/fontawesome-circle-empty.svg" alt="circle-empty" width="12" height="12"> |
| dot-circled  | <img src="images/unread-indicators/fontawesome-dot-circled.svg" alt="dot-circled" width="12" height="12">   |
| certificate  | <img src="images/unread-indicators/fontawesome-certificate.svg" alt="certificate" width="12" height="12">   |
| asterisk     | <img src="images/unread-indicators/fontawesome-asterisk.svg" alt="asterisk" width="12" height="12">         |
| speaker      | <img src="images/unread-indicators/entypo-sound.svg" alt="speaker" width="12" height="12">                  |
| lightbulb    | <img src="images/unread-indicators/fontawesome-lightbulb.svg" alt="lightbulb" width="12" height="12">       |
| star         | <img src="images/unread-indicators/fontawesome-star.svg" alt="star" width="12" height="12">                 |

```toml
# Type: string
# Values: "dot", "circle-empty", "dot-circled", "certificate", "asterisk", "speaker", "lightbulb", "star", "none"
# Default: "dot"

[sidebar.unread_indicator]
icon = "dot"
```

### `icon_size`

Ändrar storleken på ikonen för olästa meddelanden.

```toml
# Type: integer
# Values: any positive integer"
# Default: 6

[sidebar.unread_indicator]
icon_size = 6
```

### `show_on_open_buffers`

Visa indikatorer för olästa meddelanden på buffertar som har en öppen ruta.

```toml
# Type: boolean
# Values: true, false
# Default: true

[sidebar.unread_indicator]
show_on_open_buffers = false
```

### `query_as_highlight`

Behandla olästa meddelanden i querybuffertar (direktmeddelanden) som highlights för
stilen i sidopanelen. När det är på styrs indikatorn för meddelandena av
inställningarna i [`sidebar.highlight_indicator`](#highlight-indicator).

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.unread_indicator]
query_as_highlight = true
```

### `exclude`

[Uteslutningsvillkor](sv-Inclusion-Exclusion-Conditions) för vilka olästa-indikatorer
som inte ska visas. Inkluderingsvillkor går före uteslutningsvillkor.
Du kan också utesluta alla villkor genom att sätta värdet till `"all"` eller `"*"`.
Stänger inte av indikatorer för olästa highlights. Använd
[`highlight_indicator.exclude`](#exclude-1) för att stänga av indikatorer för
olästa highlights. För att dölja både indikatorer för olästa meddelanden och för highlights
för samma buffertar sätter du samma villkor på `unread_indicator.exclude` och
`highlight_indicator.exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: channel, user, & server inclusion/exclusion conditions
# Default: not set

[sidebar.unread_indicator]
exclude = { channels = ["#noisy-channel"] }
```

### `include`

[Inkluderingsvillkor](sv-Inclusion-Exclusion-Conditions) för vilka olästa-indikatorer
som ska visas. Olästa-indikatorer är på i alla villkor om de inte uttryckligen
utesluts, så den här inställningen spelar bara roll tillsammans med
inställningen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: channel, user, & server inclusion/exclusion conditions
# Default: not set

[sidebar.unread_indicator]
exclude = "*"
include = { channels = ["#woggle"] }
```

<a name="highlight-indicator"></a>
## `highlight_indicator`

Stil för indikatorn för olästa highlights i en buffert.

### `title`

Ändrar buffertens titelfärg när det finns olästa highlights

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.highlight_indicator]
title = false
```

### `icon`

Ändrar ikonen som visas när det finns olästa highlights. Använd `"none"` för att stänga av.

| Namn         | Ikon                                                                                                 |
| ------------ | :--------------------------------------------------------------------------------------------------: |
| dot          | <img src="images/highlight-indicators/fontawesome-circle.svg" alt="dot" width="12" height="12">                |
| circle-empty | <img src="images/highlight-indicators/fontawesome-circle-empty.svg" alt="circle-empty" width="12" height="12"> |
| dot-circled  | <img src="images/highlight-indicators/fontawesome-dot-circled.svg" alt="dot-circled" width="12" height="12">   |
| certificate  | <img src="images/highlight-indicators/fontawesome-certificate.svg" alt="certificate" width="12" height="12">   |
| asterisk     | <img src="images/highlight-indicators/fontawesome-asterisk.svg" alt="asterisk" width="12" height="12">         |
| speaker      | <img src="images/highlight-indicators/entypo-sound.svg" alt="speaker" width="12" height="12">                  |
| lightbulb    | <img src="images/highlight-indicators/fontawesome-lightbulb.svg" alt="lightbulb" width="12" height="12">       |
| star         | <img src="images/highlight-indicators/fontawesome-star.svg" alt="star" width="12" height="12">                 |

```toml
# Type: string
# Values: "dot", "circle-empty", "dot-circled", "certificate", "asterisk", "speaker", "lightbulb", "star", "none"
# Default: "dot"

[sidebar.highlight_indicator]
icon = "dot"
```

### `icon_size`

Ändrar storleken på ikonen för olästa highlights.

```toml
# Type: integer
# Values: any positive integer"
# Default: 6

[sidebar.highlight_indicator]
icon_size = 6
```

### `show_on_open_buffers`

Visa indikatorer för olästa meddelanden/highlights på buffertar som har en öppen ruta.

```toml
# Type: boolean
# Values: true, false
# Default: true

[sidebar.highlight_indicator]
show_on_open_buffers = false
```

### `exclude`

[Uteslutningsvillkor](sv-Inclusion-Exclusion-Conditions) för vilka olästa-indikatorer
som inte ska visas. Inkluderingsvillkor går före uteslutningsvillkor.
Du kan också utesluta alla villkor genom att sätta värdet till `"all"` eller `"*"`.
Stänger inte av indikatorer för olästa meddelanden. Använd
[`unread_indicator.exclude`](#exclude) för att stänga av indikatorer för olästa meddelanden. För att
dölja både indikatorer för olästa meddelanden och för highlights för samma buffertar sätter du
samma villkor på `unread_indicator.exclude` och `highlight_indicator.exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: channel, user, & server inclusion/exclusion conditions
# Default: not set

[sidebar.highlight_indicator]
exclude = { channels = ["#noisy-channel"] }
```

### `include`

[Inkluderingsvillkor](sv-Inclusion-Exclusion-Conditions) för vilka olästa-indikatorer
som ska visas. Olästa-indikatorer är på i alla villkor om de inte uttryckligen
utesluts, så den här inställningen spelar bara roll tillsammans med
inställningen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: channel, user, & server inclusion/exclusion conditions
# Default: not set

[sidebar.highlight_indicator]
exclude = "*"
include = { channels = ["#woggle"] }
```

## `typing_indicator`

Visa skrivindikator för querybuffertar (direktmeddelanden) i sidopanelen.
Kräver att skrivindikatorer är på, antingen [globalt](sv-Buffer#show-1) eller på [servernivå](sv-Servers#show).

### `show`

Ändra om skrivindikatorer i sidopanelen visas. Använd `"none"` för att stänga av.

Standardbeteendet beror på [`sidebar.position`](sv-Sidebar#position):
på för lodräta sidopaneler och av för vågräta sidopaneler.

```toml
# Type: string
# Values: "queries", "none"
# Default: "queries" when sidebar.position = "left" or "right", "none" when sidebar.position = "top" or "bottom"

[sidebar.typing_indicator]
show = "queries"
```

### `icon_height`

Ändra höjden på ikonen för skrivindikatorn i sidopanelen.

```toml
# Type: number 
# Values: any positive number 
# Default: 4

[sidebar.typing_indicator]
icon_height = 6
```

## `user_menu`

Inställningar för användarmenyn i sidopanelen.

### `enabled`

Styr om användarmenyn visas eller är dold i sidopanelen

```toml
# Type: boolean
# Values: true, false
# Default: true

[sidebar.user_menu]
enabled = true
```

## `padding`

Justera utfyllnaden i sidopanelen

### `buffer`

Styr utfyllnaden för bufferknappar (server, kanaler, queries) i sidopanelen.
Värdet är en lista där det första värdet är vertikal utfyllnad och det andra horisontell utfyllnad.

```toml
# Type: array
# Values: array
# Default: [2, 2]

[sidebar.padding]
buffer = [2, 5]
```

## `spacing`

Justera avstånd i sidopanelen

### `server`

Styr det vertikala avståndet mellan servrar (alltså mellan den sista bufferten för en server och serverbufferten för nästa server).

```toml
# Type: integer
# Values: any non-negative integer
# Default: 6

[sidebar.spacing]
server = 4
```
