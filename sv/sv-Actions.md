# Åtgärder

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Actions)

Åtgärder som gäller i hela programmet: hur användarens handlingar ska utföras.

## `buffer`

Hur bufferåtgärder ska utföras.

```toml
# Replace pane when clicking on channel/user names in a pane

[actions.buffer]
click_channel_name = "replace-pane"
click_nickname = "replace-pane"
```

### `click_channel_name`

Åtgärd när du klickar på ett kanalnamn i en ruta. `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med den klickade kanalen. `"new-window"` öppnar ett nytt fönster varje gång. `"no-action"` eller `"noop"` ignorerar klick på kanalnamn.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window", "no-action", "noop"
# Default: "new-pane"

[actions.buffer]
click_channel_name = "new-pane"
```

### `click_highlight`

Åtgärd när du klickar på kanalnamnet för en highlight i highlightbufferten. `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med bufferten som innehåller highlighten. `"new-window"` öppnar ett nytt fönster varje gång. `"no-action"` eller `"noop"` ignorerar klick på kanalnamnet för highlights.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window", "no-action", "noop"
# Default: "new-pane"

[actions.buffer]
click_highlight = "new-pane"
```

### `click_channel_discovery`

Åtgärd när du klickar på ett kanalnamn i rutan för kanalupptäckt. `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med den klickade kanalen. `"new-window"` öppnar ett nytt fönster varje gång. `"no-action"` eller `"noop"` ignorerar klick på kanalnamn i rutan för kanalupptäckt.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window", "no-action", "noop"
# Default: "new-pane"

[actions.buffer]
click_channel_discovery = "new-pane"
```

### `click_nickname`

Klickåtgärd när du interagerar med nick.

- `"open-query" = "buffer-action"`: Öppna en query med användaren med den angivna bufferåtgärden (`"new-pane"`, `"replace-pane"` eller `"new-window"`). `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med en query med den klickade användaren. `"new-window"` öppnar ett nytt fönster varje gång.
- `"insert-nickname"`: Infogar nicket i buffertens inmatningsfält.
- `"no-action"` eller `"noop"`: Ingen åtgärd utförs

```toml
# Type: string
# Values: "open-query" = "new-pane", "open-query" = "replace-pane", "open-query" = "new-window", "insert-nickname", "no-action", "noop"
# Default: "open-query" = "new-pane"

[actions.buffer]
click_nickname = { "open-query" = "replace-pane" }
```

### `open_internal`

Åtgärd när en intern buffert (t.ex. highlights, loggar eller kanalupptäckt) öppnas med kortkommando, kommandorad, användarmeny eller snedstrecksommando (t.ex. `/list`). `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med den interna bufferten. `"new-window"` öppnar ett nytt fönster varje gång.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
open_internal = "new-pane"
```

### `message_channel`

Åtgärd när ett tomt meddelande skickas till en kanal (med kommandot `/msg` eller `/notice`). `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med kanalen. `"new-window"` öppnar ett nytt fönster varje gång.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
message_channel = "replace-pane"
```

### `message_user`

Åtgärd när ett tomt meddelande skickas till en användare (med `Message` i användarens snabbmeny eller kommandot `/msg` eller `/notice`). `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med en query med användaren. `"new-window"` öppnar ett nytt fönster varje gång.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
message_user = "replace-pane"
```

### `join_channel`

Åtgärd när du går in i en kanal med kommandot `/join`. `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med kanalen. `"new-window"` öppnar ett nytt fönster varje gång.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.buffer]
join_channel = "replace-pane"
```

### `only_contract_expanded_message`

Alla åtgärder på ett utfällt meddelande stängs av till förmån för att fälla ihop meddelandet. Med andra ord: om värdet är `true` fäller ett klick var som helst på ett utfällt meddelande ihop det.

```toml
# Type: bool
# Values: true, false
# Default: true

[actions.buffer]
only_contract_expanded_message = false
```

### `click_image_url`

Klickåtgärd när du interagerar med URL:er till bilder i ett meddelande.

```toml
# Type: string
# Values: "open-url", "preview"
# Default: "open-url"

[actions.buffer]
click_image_url = "preview"
```

## `nicklist`

Hur nicklisteåtgärder ska utföras.

```toml
# Replace pane when clicking on a nickname in the nicklist

[actions.buffer]
click_nickname = "replace-pane"
```

### `click_nickname`

Klickåtgärd när du interagerar med nick. Om den inte är satt används beteendet som anges av [`actions.buffer.click_nickname`](#click_nickname).

- `"open-query" = "buffer-action"`: Öppna en query med användaren med den angivna bufferåtgärden (`"new-pane"`, `"replace-pane"` eller `"new-window"`). `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med en query med den klickade användaren. `"new-window"` öppnar ett nytt fönster varje gång.
- `"insert-nickname"`: Infogar nicket i buffertens inmatningsfält.
- `"no-action"` eller `"noop"`: Ingen åtgärd utförs

```toml
# Type: string
# Values: "open-query" = "new-pane", "open-query" = "replace-pane", "open-query" = "new-window", "insert-nickname", "no-action", "noop", not set
# Default: not set

[actions.nicklist]
click_nickname = { "open-query" = "replace-pane" }
```

## `notification`

Hur notisåtgärder ska utföras.

> [!NOTE]
>
> Inställningarna i den här sektionen gäller bara notiser i Linux.
>

```toml
# Open buffer in a new window when clicking on a notification

[actions.notification]
default = "open-buffer"
open_buffer = "new-window"
```

### `default`

Standardåtgärd när du klickar på en notis. När värdet är `"activate-application"`, eller när notisen saknar buffertkontext (t.ex. när du klickar på en notis om att en bevakad användare gått offline), används systemets vanliga beteende för att aktivera programmet från en notis. När det finns en buffertkontext (t.ex. när du klickar på en notis om en highlight i en kanal, då är kontexten kanalbufferten) och värdet är `"open-buffer"` öppnas buffertkontexten. Om det finns en buffertkontext och värdet är `"activate-application"` erbjuds `"open-buffer"` som en andra åtgärd (om notissystemet stöder det). När en buffert öppnas avgör [`actions.notification.open_buffer`](#open_buffer) hur den öppnas.

> [!NOTE]
>
> Den här inställningen gäller bara notiser i Linux. I andra operativsystem är standardåtgärden alltid `"activate-application"`.
>

```toml
# Type: string
# Values: "activate-application", "open-buffer"
# Default: "activate-application"

[actions.notification]
default = "open-buffer"
```

### `open_buffer`

Hur en buffert öppnas när den öppnas från en notis. `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med bufferten. `"new-window"` öppnar ett nytt fönster varje gång.

> [!NOTE]
>
> Den här inställningen gäller bara notiser i Linux. Notiser i andra operativsystem öppnar ingen särskild buffert.
>

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.notification]
open_buffer = "replace-pane"
```

## `sidebar`

Hur sidopanelsåtgärder ska utföras.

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

Åtgärd när du klickar på buffertar i sidopanelen. `"new-pane"` öppnar en ny ruta varje gång. `"replace-pane"` ersätter den fokuserade rutan med den klickade bufferten. `"new-window"` öppnar ett nytt fönster varje gång.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: "new-pane"

[actions.sidebar]
buffer = "replace-pane"
```

### `channel`

Åtgärd när du klickar på en kanalbuffert i sidopanelen. Om den inte är satt används värdet för `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
channel = "replace-pane"
```

### `query`

Åtgärd när du klickar på en användar-/querybuffert i sidopanelen. Om den inte är satt används värdet för `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
query = "new-window"
```

### `server`

Åtgärd när du klickar på en serverbuffert i sidopanelen. Om den inte är satt används värdet för `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
server = "new-pane"
```

### `internal`

Åtgärd när du klickar på en intern buffert i sidopanelen. Om den inte är satt används värdet för `buffer`.

```toml
# Type: string
# Values: "new-pane", "replace-pane", "new-window"
# Default: not set (falls back to `buffer`)

[actions.sidebar]
internal = "new-pane"
```

### `focused_buffer`

Åtgärd när du klickar på en fokuserad buffert i sidopanelen. `"close-pane"` stänger den fokuserade rutan.

```toml
# Type: string
# Values: "close-pane"
# Default: not set

[actions.sidebar]
focused_buffer = "close-pane"
```

### `cycle`

Hur du växlar mellan buffertar med [kortkommandon för att växla](sv-Keyboard#åtgärder). Om värdet är `"skip-collapsed"` hoppas buffertar som är dolda för att servern har [fällts ihop](sv-Servers#sidebar-visibility) över när du växlar till nästa/föregående (olästa) buffert. Om värdet är `"into-collapsed"` inkluderar växlingen till nästa/föregående (olästa) buffert även buffertar som är dolda för att servern har [fällts ihop](sv-Servers#sidebar-visibility) (hopfällda buffertar med en öppen ruta visas i sidopanelen).

```toml
# Type: string
# Values: "into-collapsed", "skip-collapsed"
# Default: "into-collapsed"

[actions.sidebar]
cycle = "skip-collapsed"
```
