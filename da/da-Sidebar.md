# Sidebar

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Sidebar)

Sidebarindstillinger for Woggle.

## `primary_font_size`

Konfigurér skriftstørrelsen, der bruges til titler på server- og interne buffere. Hvis den ikke er sat, bruges [`sidebar.secondary_font_size`](da-Sidebar#secondary_font_size).

```toml
# Type: integer
# Values: any positive integer or not set
# Default: not set

[sidebar]
primary_font_size = 12
```

## `primary_icon`

Konfigurér visningen af ikoner for servere og interne buffere.

```toml
# Type: integer or string
# Values: any positive integer or "hidden"
# Default: 12

[sidebar]
primary_icon = 12
```

Skjul ikoner for servere og interne buffere:

```toml
[sidebar]
primary_icon = "hidden"
```

## `secondary_font_size`

Konfigurér skriftstørrelsen, der bruges til buffere i sidebaren. Hvis den ikke er sat, bruges [`font.size`](da-Font#size).

```toml
# Type: integer
# Values: any positive integer or not set
# Default: not set

[sidebar]
secondary_font_size = 12
```

## `position`

Sidebarens placering i programvinduet.

```toml
# Type: string
# Values: "left", "top", "right", "bottom"
# Default: "left"

[sidebar]
position = "left"
```

## `max_width`

Angiv sidebarens maksimale bredde i pixels. Bruges kun, hvis `position` er `"left"` eller `"right"`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[sidebar]
max_width = 200
```

## `user_menu`

Vis eller skjul brugermenuknappen i sidebaren.

```toml
# Type: bool
# Values: true, false
# Default: true

[sidebar.user_menu]
enabled = true
```

## `collapse_button`

Vis eller skjul knappen, der bruges til at folde en servers kanaler og
queries ud og sammen. Servere kan stadig foldes ud eller sammen fra deres kontekstmenu,
når denne knap er skjult.

```toml
# Type: bool
# Values: true, false
# Default: true

[sidebar.collapse_button]
enabled = true
```

## `order_by`

Rækkefølgen, servere vises i i sidebaren.

- `"config"`: Samme rækkefølge, som de er angivet i konfigurationsfilen.
- `"alpha"`: Alfabetisk rækkefølge uden forskel på store og små bogstaver.

```toml
# Type: string
# Values: "alpha", "config"
# Default: "alpha"

[sidebar]
order_by = "config"
```

## `order_channels_by`

Rækkefølgen for kanaler, der vises i sidebaren.

- `"name"`: Sortér kanaler kun efter navn og ignorér chantypes (kanalpræfikser, f.eks. `#` og `##`).
- `"name-and-prefix"`: Sortér kanaler efter navn inklusive deres chantypes.
- `"config"`: Sortér kanaler i den rækkefølge, de står i din servers `channels`-
  liste. Kanaler, der ikke er på listen, kommer til sidst og sorteres efter standarden (`"name"`).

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

Konfigurér, hvilke interne buffere der vises i sidebaren, og om de placeres før eller efter
IRC-servere.

```toml
# Type: table
# Values: `position`, `buffers`, and `mute`
# Default: `{ position = "after-servers", buffers = [] }`

[sidebar.internal_buffers]
position = "after-servers"
buffers = ["logs", "highlights"]
```

### `position`

Styrer, om interne buffere vises før eller efter IRC-servere i sidebaren.

```toml
# Type: string
# Values: "before-servers", "after-servers"
# Default: "after-servers"

[sidebar.internal_buffers]
position = "before-servers"
```

### `buffers`

Interne buffere, der vises i sidebaren.

```toml
# Type: array of strings
# Values: "channel-discovery", "channel-monitor", "config-editor", "file-transfers", "highlights", "logs", "search"
# Default: []

[sidebar.internal_buffers]
buffers = ["highlights", "logs"]
```

### `mute`

Styrer, hvilke interne buffere der er dæmpede (skjult fra sidebaren, når de ikke har nogen ulæst-/highlight-indikator).

```toml
# Type: array
# Values: `highlights`, `logs`
# Default: []

[sidebar.internal_buffers]
mute = ["logs"]
```

## `channel_name_casing`

Ændr store/små bogstaver i kanalnavnet i kanalposterne i sidebaren.

```toml
# Type: string (optional)
# Values: "lowercase"
# Default: not set (channel name displayed as-is)

[sidebar]
channel_name_casing = "lowercase"
```

## `scrollbar`

Rullebjælke i sidebaren

### `hidden`

Om rullebjælken er skjult.

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.scrollbar]
hidden = true
```

### `width`

Rullebjælkens bredde.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[sidebar.scrollbar]
width = 5
```

### `scroller_width`

Bredden på rullebjælkens skyder.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[sidebar.scrollbar]
scroller_width = 5
```

## `unread_indicator`

Stil for indikatoren for ulæste beskeder i en buffer.

### `title`

Ændrer buffertitlens farve, når der er ulæste beskeder

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.unread_indicator]
title = false
```

### `icon`

Ændrer det ikon, der vises, når der er ulæste beskeder. Brug `"none"` for at slå det fra.

| Navn         | Ikon                                                                                              |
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

Ændrer størrelsen på ikonet for ulæste beskeder.

```toml
# Type: integer
# Values: any positive integer"
# Default: 6

[sidebar.unread_indicator]
icon_size = 6
```

### `show_on_open_buffers`

Vis indikatorer for ulæste beskeder på buffere, der har en åben rude.

```toml
# Type: boolean
# Values: true, false
# Default: true

[sidebar.unread_indicator]
show_on_open_buffers = false
```

### `query_as_highlight`

Behandl ulæste beskeder i query-buffere (direkte beskeder) som highlights i
sidebarens stil. Når den er aktiveret, styres den resulterende indikator for beskeder af
indstillingerne i [`sidebar.highlight_indicator`](#highlight-indicator).

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.unread_indicator]
query_as_highlight = true
```

### `exclude`

[Eksklusionsbetingelser](da-Inclusion-Exclusion-Conditions) for, hvor ulæst-indikatorer
ikke vises. Inklusionsbetingelser har forrang over eksklusionsbetingelser.
Du kan også udelukke alle betingelser ved at sætte den til `"all"` eller `"*"`.
Undertrykker ikke ulæste highlight-indikatorer; brug
[`highlight_indicator.exclude`](#exclude-1) for at undertrykke ulæste highlight-
indikatorer. For at skjule både ulæste besked- og highlight-indikatorer for de samme
buffere skal du sætte de samme betingelser på `unread_indicator.exclude` og
`highlight_indicator.exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: channel, user, & server inclusion/exclusion conditions
# Default: not set

[sidebar.unread_indicator]
exclude = { channels = ["#noisy-channel"] }
```

### `include`

[Inklusionsbetingelser](da-Inclusion-Exclusion-Conditions) for, hvor ulæst-indikatorer
vises. Ulæst-indikatorer er aktiveret under alle betingelser, medmindre de udtrykkeligt er
udelukket, så denne indstilling er kun relevant i kombination med indstillingen
`exclude`.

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

Stil for indikatoren for ulæste highlights i en buffer.

### `title`

Ændrer buffertitlens farve, når der er ulæste highlights

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.highlight_indicator]
title = false
```

### `icon`

Ændrer det ikon, der vises, når der er ulæste highlights. Brug `"none"` for at slå det fra.

| Navn         | Ikon                                                                                                 |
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

Ændrer størrelsen på ikonet for ulæste highlights.

```toml
# Type: integer
# Values: any positive integer"
# Default: 6

[sidebar.highlight_indicator]
icon_size = 6
```

### `show_on_open_buffers`

Vis ulæst-/highlight-indikatorer på buffere, der har en åben rude.

```toml
# Type: boolean
# Values: true, false
# Default: true

[sidebar.highlight_indicator]
show_on_open_buffers = false
```

### `exclude`

[Eksklusionsbetingelser](da-Inclusion-Exclusion-Conditions) for, hvor ulæst-indikatorer
ikke vises. Inklusionsbetingelser har forrang over eksklusionsbetingelser.
Du kan også udelukke alle betingelser ved at sætte den til `"all"` eller `"*"`.
Undertrykker ikke indikatorer for ulæste beskeder; brug
[`unread_indicator.exclude`](#exclude) for at undertrykke indikatorer for ulæste beskeder. For at
skjule både ulæste besked- og highlight-indikatorer for de samme buffere skal du sætte de
samme betingelser på `unread_indicator.exclude` og `highlight_indicator.exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: channel, user, & server inclusion/exclusion conditions
# Default: not set

[sidebar.highlight_indicator]
exclude = { channels = ["#noisy-channel"] }
```

### `include`

[Inklusionsbetingelser](da-Inclusion-Exclusion-Conditions) for, hvor ulæst-indikatorer
vises. Ulæst-indikatorer er aktiveret under alle betingelser, medmindre de udtrykkeligt er
udelukket, så denne indstilling er kun relevant i kombination med indstillingen
`exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: channel, user, & server inclusion/exclusion conditions
# Default: not set

[sidebar.highlight_indicator]
exclude = "*"
include = { channels = ["#woggle"] }
```

## `typing_indicator`

Vis skriveindikator for query-buffere (direkte beskeder) i sidebaren.
Kræver, at skriveindikatorer er aktiveret, enten [globalt](da-Buffer#show-1) eller på [serverniveau](da-Servers#show).

### `show`

Ændr, om skriveindikatorer i sidebaren vises. Brug `"none"` for at slå dem fra.

Standardadfærden afhænger af [`sidebar.position`](da-Sidebar#position):
aktiveret for lodrette sidebarer og deaktiveret for vandrette sidebarer.

```toml
# Type: string
# Values: "queries", "none"
# Default: "queries" when sidebar.position = "left" or "right", "none" when sidebar.position = "top" or "bottom"

[sidebar.typing_indicator]
show = "queries"
```

### `icon_height`

Ændr højden på sidebarens skriveindikatorikon.

```toml
# Type: number 
# Values: any positive number 
# Default: 4

[sidebar.typing_indicator]
icon_height = 6
```

## `user_menu`

Indstillinger for brugermenuen i sidebaren.

### `enabled`

Styrer, om brugermenuen vises i sidebaren eller er skjult

```toml
# Type: boolean
# Values: true, false
# Default: true

[sidebar.user_menu]
enabled = true
```

## `padding`

Justér polstringen i sidebaren

### `buffer`

Styrer polstringen for bufferknapper (server, kanaler, queries) i sidebaren.
Værdien er en liste, hvor den første værdi er lodret polstring og den anden er vandret polstring.

```toml
# Type: array
# Values: array
# Default: [2, 2]

[sidebar.padding]
buffer = [2, 5]
```

## `spacing`

Justér afstanden i sidebaren

### `server`

Styrer den lodrette afstand mellem servere (dvs. mellem den sidste buffer for én server og serverbufferen for den næste server).

```toml
# Type: integer
# Values: any non-negative integer
# Default: 6

[sidebar.spacing]
server = 4
```
