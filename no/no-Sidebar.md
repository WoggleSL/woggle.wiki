# Sidefelt

*Oversatt fra [engelsk](no-Sidebar). Rediger gjerne på GitHub.*

Innstillinger for sidefeltet i Woggle.

## `primary_font_size`

Sett skriftstørrelsen som brukes for server- og interne buffertitler. Hvis den ikke er satt, brukes [`sidebar.secondary_font_size`](no-Sidebar#secondary_font_size).

```toml
# Type: integer
# Values: any positive integer or not set
# Default: not set

[sidebar]
primary_font_size = 12
```

## `primary_icon`

Sett hvordan ikoner for servere og interne buffere vises.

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

Sett skriftstørrelsen som brukes for buffere i sidefeltet. Hvis den ikke er satt, brukes [`font.size`](no-Font#size).

```toml
# Type: integer
# Values: any positive integer or not set
# Default: not set

[sidebar]
secondary_font_size = 12
```

## `position`

Hvor sidefeltet står i programvinduet.

```toml
# Type: string
# Values: "left", "top", "right", "bottom"
# Default: "left"

[sidebar]
position = "left"
```

## `max_width`

Angi maksimal bredde på sidefeltet i piksler. Brukes bare hvis `position` er `"left"` eller `"right"`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[sidebar]
max_width = 200
```

## `user_menu`

Vis eller skjul brukermenyknappen i sidefeltet.

```toml
# Type: bool
# Values: true, false
# Default: true

[sidebar.user_menu]
enabled = true
```

## `collapse_button`

Vis eller skjul knappen som brukes til å utvide og kollapse kanalene og
queryene til en server. Servere kan fortsatt utvides eller kollapses fra
kontekstmenyen deres når denne knappen er skjult.

```toml
# Type: bool
# Values: true, false
# Default: true

[sidebar.collapse_button]
enabled = true
```

## `order_by`

Rekkefølgen serverne listes i sidefeltet.

- `"config"`: Samme rekkefølge som de er oppgitt i konfigurasjonsfilen.
- `"alpha"`: Alfabetisk rekkefølge, uavhengig av store og små bokstaver.

```toml
# Type: string
# Values: "alpha", "config"
# Default: "alpha"

[sidebar]
order_by = "config"
```

## `order_channels_by`

Rekkefølgen kanalene listes i sidefeltet.

- `"name"`: Sorter kanaler bare etter navn, uten å ta hensyn til chantypes (kanalprefikser, f.eks. `#` og `##`).
- `"name-and-prefix"`: Sorter kanaler etter navn, inkludert chantypes.
- `"config"`: Sorter kanaler i den rekkefølgen de står i serverens `channels`-liste.
  Kanaler som ikke står i listen kommer sist, sortert etter standard (`"name"`).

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

Sett hvilke interne buffere som vises i sidefeltet, og om de
står før eller etter IRC-serverne.

```toml
# Type: table
# Values: `position`, `buffers`, and `mute`
# Default: `{ position = "after-servers", buffers = [] }`

[sidebar.internal_buffers]
position = "after-servers"
buffers = ["logs", "highlights"]
```

### `position`

Styrer om interne buffere vises før eller etter IRC-serverne i sidefeltet.

```toml
# Type: string
# Values: "before-servers", "after-servers"
# Default: "after-servers"

[sidebar.internal_buffers]
position = "before-servers"
```

### `buffers`

Interne buffere som vises i sidefeltet.

```toml
# Type: array of strings
# Values: "channel-discovery", "channel-monitor", "config-editor", "file-transfers", "highlights", "logs", "search"
# Default: []

[sidebar.internal_buffers]
buffers = ["highlights", "logs"]
```

### `mute`

Styrer hvilke interne buffere som er dempet (skjult fra sidefeltet når de ikke har noen indikator for ulest melding/highlight).

```toml
# Type: array
# Values: `highlights`, `logs`
# Default: []

[sidebar.internal_buffers]
mute = ["logs"]
```

## `channel_name_casing`

Endre store og små bokstaver i kanalnavnene i sidefeltet.

```toml
# Type: string (optional)
# Values: "lowercase"
# Default: not set (channel name displayed as-is)

[sidebar]
channel_name_casing = "lowercase"
```

## `scrollbar`

Rullefelt i sidefeltet

### `hidden`

Om rullefeltet er skjult.

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.scrollbar]
hidden = true
```

### `width`

Bredden på rullefeltet.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[sidebar.scrollbar]
width = 5
```

### `scroller_width`

Bredden på rullehåndtaket i rullefeltet.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[sidebar.scrollbar]
scroller_width = 5
```

## `unread_indicator`

Stil på indikatoren for uleste meldinger i en buffer.

### `title`

Endrer fargen på buffertittelen når det finnes uleste meldinger

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.unread_indicator]
title = false
```

### `icon`

Endrer ikonet som vises når det finnes uleste meldinger. Bruk `"none"` for å slå det av.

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

Endrer størrelsen på ikonet for uleste meldinger.

```toml
# Type: integer
# Values: any positive integer"
# Default: 6

[sidebar.unread_indicator]
icon_size = 6
```

### `show_on_open_buffers`

Vis indikatorer for uleste meldinger på buffere som har et åpent pane.

```toml
# Type: boolean
# Values: true, false
# Default: true

[sidebar.unread_indicator]
show_on_open_buffers = false
```

### `query_as_highlight`

Behandle uleste meldinger i querybuffere (direktemeldinger) som highlights i
stilen i sidefeltet. Når dette er slått på, styres indikatoren for meldingene av
innstillingene i [`sidebar.highlight_indicator`](#highlight-indicator).

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.unread_indicator]
query_as_highlight = true
```

### `exclude`

[Ekskluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der indikatorer for uleste
ikke skal vises. Inkluderingsbetingelser har forrang over ekskluderingsbetingelser.
Du kan også ekskludere alle betingelser ved å sette verdien til `"all"` eller `"*"`.
Dette demper ikke indikatorer for uleste highlights. Bruk
[`highlight_indicator.exclude`](#exclude-1) for å dempe indikatorer for uleste
highlights. For å skjule både indikatorer for uleste meldinger og for highlights på samme
buffere setter du de samme betingelsene på `unread_indicator.exclude` og
`highlight_indicator.exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: channel, user, & server inclusion/exclusion conditions
# Default: not set

[sidebar.unread_indicator]
exclude = { channels = ["#noisy-channel"] }
```

### `include`

[Inkluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der indikatorer for uleste
skal vises. Indikatorer for uleste er slått på under alle betingelser med mindre de er eksplisitt
ekskludert, så denne innstillingen er bare relevant sammen med innstillingen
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

Stil på indikatoren for uleste highlights i en buffer.

### `title`

Endrer fargen på buffertittelen når det finnes uleste highlights

```toml
# Type: boolean
# Values: true, false
# Default: false

[sidebar.highlight_indicator]
title = false
```

### `icon`

Endrer ikonet som vises når det finnes uleste highlights. Bruk `"none"` for å slå det av.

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

Endrer størrelsen på ikonet for uleste highlights.

```toml
# Type: integer
# Values: any positive integer"
# Default: 6

[sidebar.highlight_indicator]
icon_size = 6
```

### `show_on_open_buffers`

Vis indikatorer for uleste/highlights på buffere som har et åpent pane.

```toml
# Type: boolean
# Values: true, false
# Default: true

[sidebar.highlight_indicator]
show_on_open_buffers = false
```

### `exclude`

[Ekskluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der indikatorer for uleste
ikke skal vises. Inkluderingsbetingelser har forrang over ekskluderingsbetingelser.
Du kan også ekskludere alle betingelser ved å sette verdien til `"all"` eller `"*"`.
Dette demper ikke indikatorer for uleste meldinger. Bruk
[`unread_indicator.exclude`](#exclude) for å dempe indikatorer for uleste meldinger. For å
skjule både indikatorer for uleste meldinger og for highlights på samme buffere, setter du
de samme betingelsene på `unread_indicator.exclude` og `highlight_indicator.exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: channel, user, & server inclusion/exclusion conditions
# Default: not set

[sidebar.highlight_indicator]
exclude = { channels = ["#noisy-channel"] }
```

### `include`

[Inkluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der indikatorer for uleste
skal vises. Indikatorer for uleste er slått på under alle betingelser med mindre de er eksplisitt
ekskludert, så denne innstillingen er bare relevant sammen med innstillingen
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

Vis skriveindikator for querybuffere (direktemeldinger) i sidefelt.
Krever at skriveindikatorer er slått på, enten [globalt](no-Buffer#show-1) eller på [servernivå](no-Servers#show).

### `show`

Endre om skriveindikatorer vises i sidefeltet. Bruk `"none"` for å slå dem av.

Standardoppførselen avhenger av [`sidebar.position`](no-Sidebar#position):
på for vertikale sidefelt og av for horisontale sidefelt.

```toml
# Type: string
# Values: "queries", "none"
# Default: "queries" when sidebar.position = "left" or "right", "none" when sidebar.position = "top" or "bottom"

[sidebar.typing_indicator]
show = "queries"
```

### `icon_height`

Endre høyden på ikonet til skriveindikatoren i sidefeltet.

```toml
# Type: number 
# Values: any positive number 
# Default: 4

[sidebar.typing_indicator]
icon_height = 6
```

## `user_menu`

Innstillinger for brukermenyen i sidefeltet.

### `enabled`

Styrer om brukermenyen vises i sidefeltet eller er skjult

```toml
# Type: boolean
# Values: true, false
# Default: true

[sidebar.user_menu]
enabled = true
```

## `padding`

Juster avstanden (padding) i sidefeltet

### `buffer`

Styrer avstanden for bufferknapper (server, kanaler, queries) i sidefeltet.
Verdien er en liste der den første verdien er vertikal avstand og den andre er horisontal avstand.

```toml
# Type: array
# Values: array
# Default: [2, 2]

[sidebar.padding]
buffer = [2, 5]
```

## `spacing`

Juster mellomrommet i sidefeltet

### `server`

Styrer det vertikale mellomrommet mellom servere (altså mellom den siste bufferen til en server og serverbufferen til neste server).

```toml
# Type: integer
# Values: any non-negative integer
# Default: 6

[sidebar.spacing]
server = 4
```
