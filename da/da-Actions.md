# Handlinger

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Actions)

Handlinger for hele programmet: hvordan brugerhandlinger skal udføres.

## `buffer`

Hvordan bufferhandlinger skal udføres.

```toml
# Replace pane when clicking on channel/user names in a pane

[actions.buffer]
click_channel_name = "replace-pane"
click_nickname = "replace-pane"
```

### `click_channel_name`

Handling ved klik på et kanalnavn i en rude. `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med den klikkede kanal. `"new-window"` åbner et nyt vindue hver gang. `"no-action"` eller `"noop"` ignorerer klik på kanalnavne.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window", "no-action", "noop"
# Default: "new-pane"

[actions.buffer]
click_channel_name = "new-pane"
```

### `click_highlight`

Handling ved klik på kanalnavnet i et highlight i highlights-bufferen. `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med den buffer, der indeholder highlightet. `"new-window"` åbner et nyt vindue hver gang. `"no-action"` eller `"noop"` ignorerer klik på kanalnavnet i highlights.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window", "no-action", "noop"
# Default: "new-pane"

[actions.buffer]
click_highlight = "new-pane"
```

### `click_channel_discovery`

Handling ved klik på et kanalnavn i kanaloversigtsruden. `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med den klikkede kanal. `"new-window"` åbner et nyt vindue hver gang. `"no-action"` eller `"noop"` ignorerer klik på kanalnavne i kanaloversigtsruden.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window", "no-action", "noop"
# Default: "new-pane"

[actions.buffer]
click_channel_discovery = "new-pane"
```

### `click_nickname`

Klikhandling ved interaktion med nicks.

- `"open-query" = "buffer-action"`: Åbn en privat samtale (query) med brugeren med den angivne bufferhandling (`"new-pane"`, `"replace-pane"` eller `"new-window"`). `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med en privat samtale med den klikkede bruger. `"new-window"` åbner et nyt vindue hver gang.
- `"insert-nickname"`: Indsætter nicket i bufferens inputfelt.
- `"no-action"` eller `"noop"`: Der udføres ingen handling

```toml
# Type: string
# Values: "open-query" = "new-pane", "open-query" = "replace-pane", "open-query" = "new-window", "insert-nickname", "no-action", "noop"
# Default: "open-query" = "new-pane"

[actions.buffer]
click_nickname = { "open-query" = "replace-pane" }
```

### `open_internal`

Handling når en intern buffer åbnes (f.eks. highlights, logge eller kanaloversigt) via tastaturgenvej, kommandolinjen, brugermenuen eller en skråstregskommando (f.eks. `/list`). `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med den interne buffer. `"new-window"` åbner et nyt vindue hver gang.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
open_internal = "new-pane"
```

### `message_channel`

Handling når der sendes en tom besked til en kanal (via kommandoen `/msg` eller `/notice`). `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med kanalen. `"new-window"` åbner et nyt vindue hver gang.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
message_channel = "replace-pane"
```

### `message_user`

Handling når der sendes en tom besked til en bruger (via `Message` i brugerens kontekstmenu eller kommandoen `/msg` eller `/notice`). `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med en privat samtale med brugeren. `"new-window"` åbner et nyt vindue hver gang.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
message_user = "replace-pane"
```

### `join_channel`

Handling når du går ind i en kanal med kommandoen `/join`. `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med kanalen. `"new-window"` åbner et nyt vindue hver gang.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
join_channel = "replace-pane"
```

### `only_contract_expanded_message`

Alle handlinger på en udvidet besked deaktiveres til fordel for at lukke beskeden. Med andre ord: hvis den er sat til `true`, folder et klik et vilkårligt sted på en udvidet besked den sammen igen.

```toml
# Type: bool
# Values: true, false
# Default: true

[actions.buffer]
only_contract_expanded_message = false
```

### `click_image_url`

Klikhandling ved interaktion med URL'er til billeder i en besked.

```toml
# Type: string
# Values: "open-url", "preview"
# Default: "open-url"

[actions.buffer]
click_image_url = "preview"
```

## `nicklist`

Hvordan handlinger i niklisten skal udføres.

```toml
# Replace pane when clicking on a nickname in the nicklist

[actions.buffer]
click_nickname = "replace-pane"
```

### `click_nickname`

Klikhandling ved interaktion med nicks. Hvis den ikke er sat, bruges den adfærd, der er angivet i [`actions.buffer.click_nickname`](#click_nickname).

- `"open-query" = "buffer-action"`: Åbn en privat samtale (query) med brugeren med den angivne bufferhandling (`"new-pane"`, `"replace-pane"` eller `"new-window"`). `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med en privat samtale med den klikkede bruger. `"new-window"` åbner et nyt vindue hver gang.
- `"insert-nickname"`: Indsætter nicket i bufferens inputfelt.
- `"no-action"` eller `"noop"`: Der udføres ingen handling

```toml
# Type: string
# Values: "open-query" = "new-pane", "open-query" = "replace-pane", "open-query" = "new-window", "insert-nickname", "no-action", "noop", not set
# Default: not set

[actions.nicklist]
click_nickname = { "open-query" = "replace-pane" }
```

## `notification`

Hvordan notifikationshandlinger skal udføres.

> [!NOTE]
>
> Indstillingerne i dette afsnit gælder kun for Linux-notifikationer.
>

```toml
# Open buffer in a new window when clicking on a notification

[actions.notification]
default = "open-buffer"
open_buffer = "new-window"
```

### `default`

Standardhandling ved klik på en notifikation. Når den er sat til `"activate-application"`, eller når notifikationen ikke har nogen bufferkontekst (f.eks. en notifikation om, at en overvåget bruger gik offline), bruges programmets almindelige aktiveringsadfærd for notifikationer. Når der er en bufferkontekst (f.eks. er konteksten kanalbufferen ved et highlight i en kanal), og den er sat til `"open-buffer"`, åbnes bufferkonteksten. Hvis der er en bufferkontekst, og `"activate-application"` er valgt, tilbydes `"open-buffer"` som sekundær handling (hvis notifikationssystemet understøtter det). Når en buffer åbnes, afgør [`actions.notification.open_buffer`](#open_buffer), hvordan den åbnes.

> [!NOTE]
>
> Denne indstilling gælder kun for Linux-notifikationer; standardhandlingen er altid `"activate-application"` på andre operativsystemer.
>

```toml
# Type: string
# Values: "activate-application", "open-buffer"
# Default: "activate-application"

[actions.notification]
default = "open-buffer"
```

### `open_buffer`

Hvordan en buffer åbnes, når den åbnes fra en notifikation. `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med bufferen. `"new-window"` åbner et nyt vindue hver gang.

> [!NOTE]
>
> Denne indstilling gælder kun for Linux-notifikationer; notifikationer på andre operativsystemer åbner ikke en bestemt buffer.
>

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.notification]
open_buffer = "replace-pane"
```

## `sidebar`

Hvordan handlinger i sidebaren skal udføres.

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

Handling ved klik på buffere i sidebaren. `"new-pane"` åbner en ny rude hver gang. `"replace-pane"` erstatter den fokuserede rude med den klikkede buffer. `"new-window"` åbner et nyt vindue hver gang.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.sidebar]
buffer = "replace-pane"
```

### `channel`

Handling ved klik på en kanalbuffer i sidebaren. Hvis den ikke er sat, bruges værdien af `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
channel = "replace-pane"
```

### `query`

Handling ved klik på en bruger-/query-buffer i sidebaren. Hvis den ikke er sat, bruges værdien af `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
query = "new-window"
```

### `server`

Handling ved klik på en serverbuffer i sidebaren. Hvis den ikke er sat, bruges værdien af `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
server = "new-pane"
```

### `internal`

Handling ved klik på en intern buffer i sidebaren. Hvis den ikke er sat, bruges værdien af `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
internal = "new-pane"
```

### `focused_buffer`

Handling ved klik på en fokuseret buffer i sidebaren. `"close-pane"` lukker den fokuserede rude.

```toml
# Type: string
# Values: "close-pane"
# Default: not set

[actions.sidebar]
focused_buffer = "close-pane"
```

### `cycle`

Hvordan der skiftes mellem buffere, når [cyklusgenvejene](da-Keyboard#handlinger) bruges. Hvis den er sat til `"skip-collapsed"`, springes buffere over, som er skjult, fordi serveren er [foldet sammen](da-Servers#sidebar-visibility), når der skiftes til næste/forrige (ulæste) buffer. Hvis den er sat til `"into-collapsed"`, medtager skiftet til næste/forrige (ulæste) buffer også buffere, der er skjult, fordi serveren er [foldet sammen](da-Servers#sidebar-visibility) (sammenfoldede buffere med en åben rude vises i sidebaren).

```toml
# Type: string
# Values: "into-collapsed", "skip-collapsed"
# Default: "into-collapsed"

[actions.sidebar]
cycle = "skip-collapsed"
```
