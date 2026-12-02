# Handlinger

*Oversatt fra [engelsk](no-Actions). Rediger gjerne på GitHub.*

Handlinger for hele programmet: hvordan brukerhandlinger skal utføres.

## `buffer`

Hvordan bufferhandlinger skal utføres.

```toml
# Replace pane when clicking on channel/user names in a pane

[actions.buffer]
click_channel_name = "replace-pane"
click_nickname = "replace-pane"
```

### `click_channel_name`

Handling når du klikker på et kanalnavn i et pane. `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med kanalen du klikket på. `"new-window"` åpner et nytt vindu hver gang. `"no-action"` eller `"noop"` ignorerer klikk på kanalnavn.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window", "no-action", "noop"
# Default: "new-pane"

[actions.buffer]
click_channel_name = "new-pane"
```

### `click_highlight`

Handling når du klikker på kanalnavnet til en highlight i highlights-bufferen. `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med bufferen som inneholder highlighten. `"new-window"` åpner et nytt vindu hver gang. `"no-action"` eller `"noop"` ignorerer klikk på kanalnavnet til highlights.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window", "no-action", "noop"
# Default: "new-pane"

[actions.buffer]
click_highlight = "new-pane"
```

### `click_channel_discovery`

Handling når du klikker på et kanalnavn i panet for kanalutforsking (channel discovery). `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med kanalen du klikket på. `"new-window"` åpner et nytt vindu hver gang. `"no-action"` eller `"noop"` ignorerer klikk på kanalnavn i panet for kanalutforsking.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window", "no-action", "noop"
# Default: "new-pane"

[actions.buffer]
click_channel_discovery = "new-pane"
```

### `click_nickname`

Klikkhandling når du samhandler med nicker.

- `"open-query" = "buffer-action"`: Åpne en query med brukeren, med den angitte bufferhandlingen (`"new-pane"`, `"replace-pane"` eller `"new-window"`). `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med en query med brukeren du klikket på. `"new-window"` åpner et nytt vindu hver gang.
- `"insert-nickname"`: Setter nicken inn i bufferens inndatafelt.
- `"no-action"` eller `"noop"`: Ingen handling utføres

```toml
# Type: string
# Values: "open-query" = "new-pane", "open-query" = "replace-pane", "open-query" = "new-window", "insert-nickname", "no-action", "noop"
# Default: "open-query" = "new-pane"

[actions.buffer]
click_nickname = { "open-query" = "replace-pane" }
```

### `open_internal`

Handling når en intern buffer åpnes (f.eks. highlights-, logs- eller channel discovery-bufferen) med hurtigtast, kommandolinjen (command bar), brukermenyen eller en skråstrekkommando (f.eks. `/list`). `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med den interne bufferen. `"new-window"` åpner et nytt vindu hver gang.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
open_internal = "new-pane"
```

### `message_channel`

Handling når en tom melding sendes til en kanal (med kommandoen `/msg` eller `/notice`). `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med kanalen. `"new-window"` åpner et nytt vindu hver gang.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
message_channel = "replace-pane"
```

### `message_user`

Handling når en tom melding sendes til en bruker (med `Message` i brukerens kontekstmeny eller kommandoen `/msg` eller `/notice`). `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med en query med brukeren. `"new-window"` åpner et nytt vindu hver gang.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
message_user = "replace-pane"
```

### `join_channel`

Handling når du går inn i en kanal med kommandoen `/join`. `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med kanalen. `"new-window"` åpner et nytt vindu hver gang.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
join_channel = "replace-pane"
```

### `only_contract_expanded_message`

Alle handlinger på en utvidet melding slås av til fordel for å lukke meldingen. Med andre ord: hvis den er satt til `true`, trekker et klikk hvor som helst på en utvidet melding den sammen igjen.

```toml
# Type: bool
# Values: true, false
# Default: true

[actions.buffer]
only_contract_expanded_message = false
```

### `click_image_url`

Klikkhandling når du samhandler med URL-er til bilder i en melding.

```toml
# Type: string
# Values: "open-url", "preview"
# Default: "open-url"

[actions.buffer]
click_image_url = "preview"
```

## `nicklist`

Hvordan handlinger i nikklisten skal utføres.

```toml
# Replace pane when clicking on a nickname in the nicklist

[actions.buffer]
click_nickname = "replace-pane"
```

### `click_nickname`

Klikkhandling når du samhandler med nicker. Hvis den ikke er satt, brukes oppførselen som er angitt av [`actions.buffer.click_nickname`](#click_nickname).

- `"open-query" = "buffer-action"`: Åpne en query med brukeren, med den angitte bufferhandlingen (`"new-pane"`, `"replace-pane"` eller `"new-window"`). `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med en query med brukeren du klikket på. `"new-window"` åpner et nytt vindu hver gang.
- `"insert-nickname"`: Setter nicken inn i bufferens inndatafelt.
- `"no-action"` eller `"noop"`: Ingen handling utføres

```toml
# Type: string
# Values: "open-query" = "new-pane", "open-query" = "replace-pane", "open-query" = "new-window", "insert-nickname", "no-action", "noop", not set
# Default: not set

[actions.nicklist]
click_nickname = { "open-query" = "replace-pane" }
```

## `notification`

Hvordan varselhandlinger skal utføres.

> [!NOTE]
>
> Innstillingene i denne seksjonen gjelder bare for varsler på Linux.
>

```toml
# Open buffer in a new window when clicking on a notification

[actions.notification]
default = "open-buffer"
open_buffer = "new-window"
```

### `default`

Standardhandling når du klikker på et varsel. Når den er satt til `"activate-application"`, eller når varselet ikke har noen bufferkontekst (f.eks. når du klikker på et varsel om at en overvåket bruker gikk av nett), brukes standardoppførselen for å aktivere programmet fra varsler. Når det finnes en bufferkontekst (f.eks. når du klikker på et varsel om en highlight i en kanal, er konteksten kanalbufferen) og den er satt til `"open-buffer"`, åpnes bufferkonteksten. Hvis det finnes en bufferkontekst og `"activate-application"` er satt, tilbys `"open-buffer"` som sekundær handling (hvis varslingssystemet støtter det). Når en buffer åpnes, avgjør [`actions.notification.open_buffer`](#open_buffer) hvordan den åpnes.

> [!NOTE]
>
> Denne innstillingen gjelder bare for varsler på Linux. På andre operativsystemer er standardhandlingen alltid `"activate-application"`.
>

```toml
# Type: string
# Values: "activate-application", "open-buffer"
# Default: "activate-application"

[actions.notification]
default = "open-buffer"
```

### `open_buffer`

Hvordan en buffer åpnes når den åpnes fra et varsel. `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med bufferen. `"new-window"` åpner et nytt vindu hver gang.

> [!NOTE]
>
> Denne innstillingen gjelder bare for varsler på Linux. Varsler på andre operativsystemer åpner ikke en bestemt buffer.
>

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.notification]
open_buffer = "replace-pane"
```

## `sidebar`

Hvordan handlinger i sidefeltet skal utføres.

```toml
# Open a new pane when clicking on a buffer in the sidebar
# (or close the buffer if it's already open)

[actions.sidebar]
buffer = "new-pane"
channel = "replace-pane"
query = "new-window"
focused_buffer = "close-pane"
```

### `buffer`

Handling når du klikker på buffere i sidefeltet. `"new-pane"` åpner et nytt pane hver gang. `"replace-pane"` erstatter panet i fokus med bufferen du klikket på. `"new-window"` åpner et nytt vindu hver gang.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.sidebar]
buffer = "replace-pane"
```

### `channel`

Handling når du klikker på en kanalbuffer i sidefeltet. Hvis den ikke er satt, brukes verdien til `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
channel = "replace-pane"
```

### `query`

Handling når du klikker på en bruker-/querybuffer i sidefeltet. Hvis den ikke er satt, brukes verdien til `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
query = "new-window"
```

### `server`

Handling når du klikker på en serverbuffer i sidefeltet. Hvis den ikke er satt, brukes verdien til `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
server = "new-pane"
```

### `internal`

Handling når du klikker på en intern buffer i sidefeltet. Hvis den ikke er satt, brukes verdien til `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
internal = "new-pane"
```

### `focused_buffer`

Handling når du klikker på bufferen som har fokus i sidefeltet. `"close-pane"` lukker panet i fokus.

```toml
# Type: string
# Values: "close-pane"
# Default: not set

[actions.sidebar]
focused_buffer = "close-pane"
```

### `cycle`

Hvordan det byttes mellom buffere med [bytte-hurtigtastene](no-Keyboard#handlinger). Hvis den er satt til `"skip-collapsed"`, hoppes buffere som er skjult fordi serveren er [kollapset](no-Servers#sidebar-visibility) over når du bytter til neste/forrige (uleste) buffer. Hvis den er satt til `"into-collapsed"`, tas også buffere som er skjult fordi serveren er [kollapset](no-Servers#sidebar-visibility) med når du bytter til neste/forrige (uleste) buffer (kollapsede buffere med et åpent pane vises i sidefeltet).

```toml
# Type: string
# Values: "into-collapsed", "skip-collapsed"
# Default: "into-collapsed"

[actions.sidebar]
cycle = "skip-collapsed"
```
