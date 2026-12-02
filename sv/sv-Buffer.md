# Buffert

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Buffer)

Buffertinställningar för Woggle.

## `line_spacing`

Styr avståndet mellan meddelanden i buffertar

```toml
# Type: integer
# Values: positive integers
# Default: 0

[buffer]
line_spacing = 4
```

## `scroll_position_on_open`

Scrollposition i bufferten när den öppnas.

```toml
# Type: string
# Values: "oldest-unread", "newest"
# Default: "oldest-unread"

[buffer]
scroll_position_on_open = "newest"
```

## `backlog_separator`

Anpassa när backlog-avgränsaren visas i en buffert

### `hide_when_all_read`

Dölj backlog-avgränsaren när alla meddelanden i bufferten har markerats som lästa.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.backlog_separator]
hide_when_all_read = true
```

### `text`

Ange texten för backlog-avgränsaren eller stäng av den

```toml
# Type: boolean or string
# Values: boolean or any string
# Default: true

[buffer.backlog_separator]
text = false
```

## `channel`

Kanalspecifika inställningar

### `channel_name_casing`

Ändra skiftläget på kanalnamnet i kanalrutans titel.

```toml
# Type: string (optional)
# Values: "lowercase"
# Default: not set (channel name displayed as-is)

[buffer.channel]
channel_name_casing = "lowercase"
```

### `message`

Meddelandeinställningar i en kanalbuffert.

#### `show_emoji_reacts`

Om emojireaktioner på meddelanden ska visas (om [IRCv3 React](https://ircv3.net/specs/client-tags/react) stöds av servern).

```toml
# Type: boolean
# Values: "true", "false"
# Default: "true"

[buffer.channel.message]
show_emoji_reacts = true
```

#### `max_reaction_display`

Högsta antal tecken som användaren kan se (Unicode-grafemkluster) i en reaktion.
Om en reaktion överskrider det här värdet kortas den av vid visning till de första `max_reaction_display` grafemklustren.

```toml
# Type: integer
# Values: positive integers
# Default: 5

[buffer.channel.message]
max_reaction_display = 5
```

#### `max_reaction_chars`

Högsta antal tecken som användaren kan se (Unicode-grafemkluster) i en reaktion.
Om en reaktion överskrider det här värdet sparas den inte.

```toml
# Type: integer
# Values: positive integers
# Default: 64

[buffer.channel.message]
max_reaction_chars = 64
```

### `nicklist`

Nicklisteinställningar i en kanalbuffert.

#### `alignment`

Horisontell justering av nick.

```toml
# Type: string
# Values: "left", "right"
# Default: "left"

[buffer.channel.nicklist]
alignment = "left"
```

#### `enabled`

Styr om nicklistan ska visas som standard.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.channel.nicklist]
enabled = true
```

#### `position`

Nicklistans placering i rutan.

```toml
# Type: string
# Values: "left", "right"
# Default: "left"

[buffer.channel.nicklist]
position = "right"
```

#### `show_access_levels`

Visa åtkomstnivå(er) framför nick (`@`, `+`, `~` osv.).

```toml
# Type: string
# Values: "all", "highest", or "none"
# Default: "highest"

[buffer.channel.nicklist]
show_access_levels = "all"
```

#### `show_bot_icon`

Visa en ikon bredvid nick för användare som identifierats som botar.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.channel.nicklist]
show_bot_icon = true
```

#### `truncate`

Korta av nick i nicklistan till en högsta längd. Har ingen effekt när [`buffer.channel.nicklist.width`](#width) är satt. Om den inte är satt används [`buffer.nickname.truncate`](#truncate-1).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.channel.nicklist]
truncate = 10
```

#### `width`

Åsidosätt nicklistans bredd i pixlar.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.channel.nicklist]
width = 150
```

#### `scrollbar`

Rullningslist i nicklistan

<a name="nicklist-scrollbar-hidden"></a>
##### `hidden`

Om rullningslisten är dold.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.channel.nicklist.scrollbar]
hidden = false
```

<a name="nicklist-scrollbar-width"></a>
##### `width`

Nicklistans rullningslistbredd.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[buffer.channel.nicklist.scrollbar]
width = 5
```

<a name="nicklist-scrollbar-scroller-width"></a>
##### `scroller_width`

Bredden på nicklistans rullningslists skjutreglage.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[buffer.channel.nicklist.scrollbar]
scroller_width = 5
```

### `topic_banner`

Inställningar för ämnesbannern i en kanalbuffert.

#### `enabled`

Styr om ämnesbannern ska visas som standard.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.channel.topic_banner]
enabled = true
```

#### `max_lines`

Antal synliga rader i ämnesbannern innan du måste rulla.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 2

[buffer.channel.topic_banner]
max_lines = 2
```

## `chathistory`

Inställningar för IRCv3-tillägget [`chathistory`](https://ircv3.net/specs/extensions/chathistory)

### `infinite_scroll`

Begär automatiskt äldre historik när du rullar till toppen av en kanal-/querybuffert

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.chathistory]
infinite_scroll = true
```

## `commands`

Kommandoinställningar.

### `show_description`

Visa eller dölj beskrivningen av ett kommando

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands]
show_description = true
```

### `aliases`

Definiera egna alias för snedstrecksommandon.

```toml
# Type: map
# Values: map with string key/value pairs
# Default: {}

[buffer.commands.aliases]
op = "/mode #woggle +ooo $1 $2 $3"
halloy = "/me says halloy to $1!"
topic = "/topic #woggle $1-"
deopme = "/mode -o $nick"
np = "/exec mpc current --format '/me is now playing %artist% - %title%'"
```

Använd `$1` till `$9` för att infoga positionsargument. Ett bindestreck efter
argumentnumret (t.ex. `$1-`) betyder att alla följande argument
också ingår i argumentet. Till exempel expanderas `/topic our new topic`
för aliaset som definierats som `topic = "/topic #woggle $1-"` till
`/topic #woggle our new topic`.

Valfria argument går också att göra med `?`, t.ex. `$1?`. Observera att
du inte kan ha obligatoriska argument efter valfria argument.

Du kan också använda platshållare som känner till sammanhanget:

- `$nick` infogar ditt aktuella nick.
- `$channel` infogar namnet på den aktiva kanalen.
- `$server` infogar namnet på den aktiva servern.

Alias måste utgå från befintliga snedstrecksommandon, så för att
skicka ett vanligt meddelande ska kommandot `/msg` (eller motsvarande, som
kommandot `/plain`/`/format`) användas. Till exempel `welcome =
"/msg $channel welcome to IRC $1, enjoy your stay!"`.

- Alias går före inbyggda kommandon med samma namn.
- Alias expanderas bara en gång. Alias expanderar inte andra alias.

### `exec`

Konfigurera `/exec`.

> [!WARNING]
> `/exec` kör ett lokalt skalkommando på din dator. Slå bara på det om du litar på kommandona du tänker köra.

Se [guiden Exec Command](sv-Exec-Command) för några enkla exempel.

#### `enabled`

Slå på `/exec`.
När det är avstängt visas ett fel när du skickar `/exec`, i stället för att skalkommandot körs.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.commands.exec]
enabled = false
```

#### `timeout`

Tid i sekunder att vänta innan `/exec` avbryts.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[buffer.commands.exec]
timeout = 5
```

#### `max_output_bytes`

Högsta antal stdout-byte som accepteras från `/exec`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 4096

[buffer.commands.exec]
max_output_bytes = 4096
```

### `sysinfo`

Ställ in vilka delar av systeminformationen som visas när du använder kommandot `/sysinfo`

#### `cpu`

Visa CPU-information (processorns märke och modell)

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
cpu = true
```

#### `memory`

Visa minnesinformation

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
memory = true
```

#### `gpu`

Visa information om grafikkortet (adapter och backend)

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
gpu = true
```

#### `os`

Visa information om operativsystemet (version och kärna)

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
os = true
```

#### `uptime`

Visa information om systemets drifttid

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
uptime = true
```

### `quit`

Konfigurera kommandot `QUIT`

#### `default_reason`

Standardanledning när du lämnar (servern)

```toml
# Type: String
# Values: string value
# Default: ""

[buffer.commands.quit]
default_reason = "See you later all!"
```

### `part`

Konfigurera kommandot `PART`

#### `default_reason`

Standardanledning när du lämnar (en kanal)

```toml
# Type: String
# Values: string value
# Default: ""

[buffer.commands.part]
default_reason = "I'll be back!"
```

## `date_separators`

Anpassa hur datumavgränsare visas i en buffert

### `format`

Styr datumformatet. Det förväntade formatet är [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html).

```toml
# Type: string
# Values: any valid strftime string
# Default: "%A, %B %-d"

[buffer.date_separators]
format = "%A, %B %-d"
```

### `show`

Visa datumavgränsare.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.date_separators]
show = true
```

## `emojis`

Emojiinställningar.

```toml
[buffer.emojis]
show_picker = true
skin_tone = "default"
auto_replace = true
```

### `show_picker`

Visa emojiväljaren när du skriver `:shortcode:` i textfältet.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.emojis]
show_picker = true
```

### `skin_tone`

Hudton som väljs när du väljer en emoji.

```toml
# Type: string
# Values: "default", "light", "medium-light", "medium", "medium-dark", "dark"
# Default: "default"

[buffer.emojis]
skin_tone = "default"
```

### `auto_replace`

Ersätt automatiskt `:shortcode:` i textfältet med motsvarande emoji.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.emojis]
auto_replace = true
```

### `characters_to_trigger_picker`

Minsta antal tecken efter `:` som krävs för att emojiväljaren ska visas.
T.ex. visar `:D` inte emojiväljaren om inte `characters_to_trigger_picker` är mindre än eller lika med `1`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 2

[buffer.emojis]
characters_to_trigger_picker = 2
```

## `internal_messages`

Interna meddelanden är meddelanden som skickas av Woggle självt.

### `default`

Standardinställningar som används för alla interna meddelanden när inget särskilt värde har angetts för den specifika typen av internt meddelande.

#### `enabled`

Styr om interna meddelanden är på som standard.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.internal_messages.default]
enabled = true
```

#### `smart`

Visa som standard bara interna meddelanden som tagits emot inom angiven tid (sekunder).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.internal_messages.default]
smart = 180
```

### `error`

Interna meddelanden som räknas som "fel", till exempel när en anslutning bröts eller när anslutningen till en server misslyckades.

#### `enabled`

Styr om den här typen av interna meddelanden är på.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.internal_messages.error]
enabled = true
```

#### `smart`

Visa bara interna meddelanden som tagits emot inom angiven tid (sekunder).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.internal_messages.error]
smart = 180
```

### `success`

Interna meddelanden som räknas som "lyckade", till exempel när en anslutning återställdes eller när anslutningen till en server lyckades.

#### `enabled`

Styr om den här typen av interna meddelanden är på.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.internal_messages.success]
enabled = true
```

#### `smart`

Visa bara interna meddelanden som tagits emot inom angiven tid (sekunder).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.internal_messages.success]
smart = 180
```

## `mark_as_read`

När en buffert ska markeras som läst

### `on_application_exit`

När programmet avslutas (alla buffertar, öppna eller stängda, markeras som lästa när programmet avslutas).

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.mark_as_read]
on_application_exit = false
```

### `on_buffer_close`

När en buffert stängs (en buffert räknas som stängd när den ersätts eller om den är öppen när programmet avslutas). Om värdet är `"scrolled-to-bottom"` markeras en buffert bara som läst om den är rullad längst ner när den stängs (alltså om de senaste meddelandena syns).

```toml
# Type: boolean
# Values: true, false, "scrolled-to-bottom"
# Default: "scrolled-to-bottom"

[buffer.mark_as_read]
on_buffer_close = "scrolled-to-bottom"
```

### `on_scroll_to_bottom`

När du rullar längst ner i en buffert.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.mark_as_read]
on_scroll_to_bottom = true
```

### `on_message_sent`

När du skickar ett meddelande till bufferten.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.mark_as_read]
on_message_sent = true
```

### `on_message`

Markerar som läst när Woggle har fokus och ett nytt meddelande kommer in i en buffert som är rullad längst ner. Om värdet är `"focused"` markeras nya meddelanden som lästa bara i den buffert som just nu har fokus, medan `"open"` markerar meddelanden som lästa i alla öppna buffertar.

```toml
# Type: boolean
# Values: "focused", "open", "none"
# Default: "focused"

[buffer.mark_as_read]
on_message = "open"
```

## `close`

Följdeffekter när buffertar stängs.

### `query`

Vad som händer när en ruta med en querybuffert stängs eller ersätts.
- `"keep"`: stäng inte queryn när dess ruta stängs eller ersätts med en annan
- `"close-pane"`: när rutan stängs stängs även queryn (när rutan ersätts stängs inte queryn)
- `"close-buffer"`: när rutan stängs eller ersätts stängs även queryn

```toml
# Type: string
# Values: "close-pane", "close-buffer", "keep"
# Default: "keep"

[buffer.close]
query = "keep"
```

## `nickname`

Anpassa hur nick visas i en buffert.

### `alignment`

Horisontell justering av nick.

```toml
# Type: string
# Values: "left", "right", "top"
# Default: "left"

[buffer.nickname]
alignment = "right"
```

### `away`

Styr utseendet på nick som är borta.

```toml
# Type: string or object
# Values: "dimmed", "none" or { dimmed = float }
# Default: "dimmed"
[buffer.nickname]
away = "dimmed"

# with custom dimming alpha value (0.0-1.0)
[buffer.nickname]
away = { dimmed = 0.5 }

# no away indication
[buffer.nickname]
away = "none"
```

### `brackets`

Hakparenteser runt nick.

```toml
# Type: string
# Values: { left = "<any string>", right = "<any string>" }
# Default: { left = "", right = "" }

[buffer.nickname]
brackets = { left = "<", right = ">" }
```

### `color`

Nickfärger i hela nickgränssnittet, inklusive kanalmeddelanden, nicklistor och nickrelaterade kontroller. `"unique"` genererar färger genom att slumpa nyansen, medan mättnad och ljushet behålls från temats nickfärg. `{ palette = [...] }` ger varje nick en av de angivna hexfärgerna.

```toml
# Type: string or object
# Values: "solid", "unique", or { palette = ["#RRGGBB", ...] }
# Default: "unique"

[buffer.nickname]
color = "unique"

[buffer.nickname]
color = { palette = ["#B11E3A", "#2A7FFF", "#1E9E5A"] }
```

### `color_override`

Ange färger för vissa nick eller nickmönster. Om fler än en regel
matchar används den första regeln. Nicklistor bryr sig som standard inte om stora och små
bokstäver. Sätt `case_insensitive = false` för att matcha exakt stavning.

De här färgerna ersätter nickens metadatafärger och standardvärdet för [`color`](#color).
Stilar för borta och offline gäller fortfarande.

```toml
# Match one or more exact nicknames.
[[buffer.nickname.color_override]]
nicknames = ["alice", "bob"]
color = "#61AFEF"

[[buffer.nickname.color_override]]
nicknames = ["CaseSensitiveNick"]
case_insensitive = false
color = "#C678DD"

# Match nicknames with a regular expression.
[[buffer.nickname.color_override]]
regex = '''^\[.*\]$'''
color = "#98C379"
```

### `offline`

Styr färgen på nick som är offline. Kan kombinera en färgkälla med dämpning (samma alfaalternativ som [`away`](#away)). Etiketten "(Offline)" är oberoende av den här inställningen.

```toml
# Type: string or object
# Values: "solid", "dimmed", "none", { dimmed = float }, or { color = "...", alpha = "..." }
# Default: "solid"
#
# color: "theme" (theme nickname_offline, else nick color) or "nickname" (keep nick color)
# alpha: same as away - "dimmed", "none", or { dimmed = float }

[buffer.nickname]
offline = "solid"
# same as { color = "theme", alpha = "none" }

[buffer.nickname]
offline = "dimmed"
# same as { color = "nickname", alpha = "dimmed" }

[buffer.nickname]
offline = { dimmed = 0.5 }
# same as { color = "nickname", alpha = { dimmed = 0.5 } }

# theme offline color and dim together
[buffer.nickname]
offline = { color = "theme", alpha = "dimmed" }

[buffer.nickname]
offline = { color = "theme", alpha = { dimmed = 0.5 } }

# no offline color styling
[buffer.nickname]
offline = "none"
```

### `show_access_levels`

Visa åtkomstnivå(er) framför nick (`@`, `+`, `~` osv.).

```toml
# Type: string
# Values: "all", "highest", or "none"
# Default: "highest"

[buffer.nickname]
show_access_levels = "none"
```

### `show_bot_icon`

Visa en ikon bredvid nick för användare som identifierats som botar.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.nickname]
show_bot_icon = true
```

### `shown_status`

Vilken status som ska visas (av antingen `away` eller `offline`): användarens aktuella status (`"current"`) eller statusen när meddelandet skickades (`"historical"`).

```toml
# Type: string or object
# Values: "current" or "historical"
# Default: "current"
[buffer.nickname]
shown_status = "current"
```

### `truncate`

Korta av nick i bufferten till en högsta längd

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.nickname]
truncate = 10
```

### `hide_consecutive`

Dölj nicket om flera meddelanden i rad kommer från samma användare.

> [!WARNING]
> `hide_consecutive` fungerar inte tillsammans med `alignment = "top"` .

#### `enabled`

Om värdet anges som `{ smart = integer }` döljs nicket för flera meddelanden i rad
från samma användare där varje meddelande kommer inom `smart` sekunder från det förra.

```toml
# Type: boolean
# Values: true, false, or { smart = integer }
# Default: false

[buffer.nickname.hide_consecutive]
enabled = true

# hide if the previous message was from the same user and sent within 2m of the current message
[buffer.nickname.hide_consecutive]
enabled = { smart = 120 }
```

#### `show_after_previews`

Visa nick efter meddelanden med synliga bild- eller länkförhandsvisningar.
Observera: har ingen effekt när `enabled = false`.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.nickname.hide_consecutive]
show_after_previews = true
```

## server_messages

Servermeddelanden är meddelanden som skickas från en IRC-server.

```toml
# Hide all join messages except for #woggle channel:

[buffer.server_messages.join]
exclude = "*"
include = { channels = ["#woggle"] }

# Hide all part messages

[buffer.server_messages.part]
enabled = false
```

### Typer

| **Händelsetyp**       | **Beskrivning**                                                                                                           |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `away`                | Meddelandet är ett automatiskt svar på ett direktmeddelande, skickat när en användare är borta                            |
| `change_host`         | Meddelandet skickas när en användare byter värd                                                                           |
| `change_mode`         | Meddelandet skickas när ett mode sätts                                                                                    |
| `change_nick`         | Meddelandet skickas när en användare byter nick                                                                           |
| `change_topic`        | Meddelandet skickas när ämnet i en kanal ändras (eller när ämnet begärs via /topic)                                       |
| `invite`              | Meddelandet skickas när en användare bjuds in till en kanal                                                               |
| `join`                | Meddelandet skickas när en användare går in i en kanal                                                                    |
| `join_topic`          | Meddelandet skickas när klienten går in i en kanal (inkluderar inte meddelandet som skickas när ämnet ändras)             |
| `kick`                | Meddelandet skickas när en användare kickas från en kanal                                                                 |
| `monitored_offline`   | Meddelandet skickas när en bevakad användare går offline                                                                  |
| `monitored_online`    | Meddelandet skickas när en bevakad användare går online                                                                   |
| `part`                | Meddelandet skickas när en användare lämnar en kanal                                                                      |
| `quit`                | Meddelandet skickas när en användare avslutar anslutningen till en kanal eller server                                     |
| `request_topic`       | Meddelandet är svaret på en `/topic`-förfrågan om kanalens ämne                                                           |
| `standard_reply_fail` | Meddelandet skickas när ett kommando/en funktion misslyckas eller det blir fel med sessionen                              |
| `standard_reply_note` | Meddelandet skickas när det finns information om ett kommando/en funktion eller sessionen                                 |
| `standard_reply_warn` | Meddelandet skickas när det finns återkoppling om ett kommando/en funktion eller sessionen                                |
| `wallops`             | Meddelandet skickas av operatörer till alla användare med mode +w i nätverket                                             |
| `default`             | Pseudotyp som ger reservinställningar för när en viss händelsetyp inte har konfigurerats                                  |

#### `enabled`

Styr om den här typen av servermeddelande är på. Om värdet är `false` kan de mottagna meddelandena fortfarande visas om värdet senare sätts till `true`. För `join_topic` gäller särskilt: om värdet är `"drop"` utesluts meddelandet helt ur kanalhistoriken (inte bara dolt).

```toml
# Type: boolean
# Values: true, false
# Default: true (except for join_topic, which is "drop", and change_host, which is false)

[buffer.server_messages.<server_message>]
enabled = true
```

#### `smart`

| **Händelsetyp**       | **Beteende**                                                                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `away`                | Visa bara om inget `away`-meddelande har visats inom angivet tidsintervall (sekunder) före det nya `away`-meddelandet     |
| alla andra typer      | Visa bara servermeddelandet om användaren har skickat ett meddelande inom angivet tidsintervall (sekunder) före servermeddelandet |

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.server_messages.<server_message>]
smart = 180
```

#### `exclude`

[Uteslutningsvillkor](sv-Inclusion-Exclusion-Conditions) där servermeddelandet
döljs. Inkluderingsvillkor går före uteslutningsvillkor.
Du kan också utesluta alla villkor genom att sätta värdet till `"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: user, channel, & server inclusion/exclusion conditions
# Default: not set

[buffer.server_messages.<server_message>]
exclude = "*"
```

#### `include`

[Inkluderingsvillkor](sv-Inclusion-Exclusion-Conditions) där servermeddelandet
visas. Servermeddelanden visas i alla villkor (när de är på)
om de inte uttryckligen utesluts, så den här inställningen spelar bara roll tillsammans med
inställningen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: user, channel, & server inclusion/exclusion conditions
# Default: not set

[buffer.server_messages.<server_message>]
include = { channels = ["#woggle"] }
```

#### `dimmed`

Dämpa servermeddelandet. Antingen automatiskt, utifrån text- och bakgrundsfärger (genom att sätta värdet till `true`), eller ange ett dämpningsvärde från `0.0` (genomskinligt) till `1.0` (ingen dämpning).

```toml
# Type: bool or float
# Values: true, false, or float
# Default: by type, see table

[buffer.server_messages.<server_message>]
dimmed = true
```

> [!NOTE]
> | **Händelsetyp**        | **Standard** |
> | ---------------------- | ----------- |
> | `away`                 | `true`      |
> | `change_host`          | `true`      |
> | `change_mode`          | `false`     |
> | `change_nick`          | `true`      |
> | `change_topic`         | `false`     |
> | `invite`               | `false`     |
> | `join`                 | `true`      |
> | `join_topic`           | `true`      |
> | `kick`                 | `false`     |
> | `monitored_offline`    | `false`     |
> | `monitored_online`     | `false`     |
> | `part`                 | `true`      |
> | `quit`                 | `true`      |
> | `request_topic`        | `false`     |
> | `standard_reply_fail`  | `false`     |
> | `standard_reply_note`  | `false`     |
> | `standard_reply_warn`  | `false`     |
> | `wallops`              | `false`     |

#### `triggers_unread`

Om ett meddelande av den här typen ska ge bufferten tillståndet oläst.

```toml
# Type: bool
# Values: true, false
# Default: by type, see table

[buffer.server_messages.<server_message>]
triggers_unread = true
```

> [!NOTE]
> | **Händelsetyp**        | **Standard** |
> | ---------------------- | ----------- |
> | `away`                 | `false`     |
> | `change_host`          | `false`     |
> | `change_mode`          | `false`     |
> | `change_nick`          | `false`     |
> | `change_topic`         | `true`      |
> | `invite`               | `true`      |
> | `join`                 | `false`     |
> | `join_topic`           | `false`     |
> | `kick`                 | `true`      |
> | `monitored_offline`    | `true`      |
> | `monitored_online`     | `true`      |
> | `part`                 | `false`     |
> | `quit`                 | `false`     |
> | `request_topic`        | `true`      |
> | `standard_reply_fail`  | `true`      |
> | `standard_reply_note`  | `true`      |
> | `standard_reply_warn`  | `true`      |
> | `wallops`              | `true`      |

#### `username_format`

Justera hur mycket information som visas om ett användarnamn i servermeddelanden. Om du väljer `"short"` visas bara nicket. Om du väljer `"full"` visas nick, användarnamn och värdnamn (om det finns).

> [!NOTE]
> Alla servermeddelanden använder inte den här inställningen.

```toml
# Type: string
# Values: "full", "short"
# Default: "full"

[buffer.server_messages.<server_message>]
username_format = "full"
```

### `condense`

Slå ihop flera servermeddelanden i rad till ett enda förkortat meddelande.

#### `messages`

 Meddelandetyper som ska slås ihop. Typer som stöds:

| **Händelsetyp** | **Symbol** |
| -------------- | ---------- |
| `change-host`  | `→`        |
| `change-nick`  | `→`        |
| `join`         | `+`        |
| `part`         | `-`        |
| `quit`         | `-`        |
| `kick`         | `!`        |

```toml
# Type: array of strings
# Values: ["change-host", "change-nick", "join", "kick", "part", "quit"]
# Default: ["change-host", "change-nick", "join", "part", "quit"]

[buffer.server_messages.condense]
messages = ["change-nick", "join", "part", "quit"]
```

Symbolernas färg och teckenstil tas från temainställningen för den händelsetypen. Vi rekommenderar att du anger färger för de ihopslagna meddelandena i ditt [tema](sv-Themes). De färgerna används för förkortningarna i de ihopslagna meddelandena. Till exempel kan de här temainställningarna läggas till:

```toml
[buffer.server_messages]
join = "#efff95"
part = "#ff6b77"
quit = "#ff6b77"
```

#### `dimmed`

Dämpa ihopslagna meddelanden. Antingen automatiskt, utifrån text- och bakgrundsfärger (genom att sätta värdet till `true`), eller ange ett dämpningsvärde från `0.0` (genomskinligt) till `1.0` (ingen dämpning).

```toml
# Type: boolean or float
# Values: true, false, or float
# Default: true

[buffer.server_messages.condense]
dimmed = true
```

#### `format`

Hur ihopslagna meddelanden ska formateras:

- `"brief"`:  Visa bara ändringar av kanalens tillstånd. Om en användare går in och sedan lämnar visas inget meddelande. Om en användare går in, lämnar och går in igen visas att användaren gick in i kanalen (`+`).
- `"detailed"`: Ta med meddelanden som inte ändrar kanalens tillstånd, men visa inte upprepade händelser. Om en användare går in och sedan lämnar visas ett ihopslaget meddelande med båda händelserna (`+-`). Men om en användare går in och lämnar många gånger i rad visas bara att användaren lämnade och gick in igen (alltså fortfarande `+-`).
- `"full"`:  Ta med alla meddelanden i det ihopslagna meddelandet. Om en användare går in och lämnar tre gånger visas en symbol för varje händelse (`+-+-+-`).
- `"summary"`:  Ta med en sammanfattning av händelserna med samma hantering av upprepade händelser som `"detailed"`. Par av gå in och lämna räknas som användare som "tittade förbi", och par av lämna och gå in som användare som "smet ut en stund".

```toml
# Type: string
# Values: "brief", "detailed", "full", "summary"
# Default: "brief"

[buffer.server_messages.condense]
format = "full"
```

#### `icon`

Markörstil för ihopslagna servermeddelanden.

```toml
# Type: string
# Values: "none", "chevron", "dot"
# Default: "none"

[buffer.server_messages.condense]
icon = "chevron"
```

#### `max`

Högsta antal användarposter som visas i en ihopslagen grupp.

```toml
# Type: integer
# Default: not set (show all)

[buffer.server_messages.condense]
max = 20
```

#### `timestamp`

Styr vilken tidsstämpel som visas för en ihopslagen grupp:

- `"range"`: Visa start- och sluttidsstämplarna som ett intervall.
- `"start"`: Visa tidsstämpeln för det första ihopslagna meddelandet.
- `"end"`: Visa tidsstämpeln för det sista ihopslagna meddelandet.
- `"none"`: Visa ingen tidsstämpel.

```toml
# Type: string
# Values: "range", "start", "end", "none"
# Default: "range"

[buffer.server_messages.condense]
timestamp = "end"
```

## `status_message_prefix`

Inställningar för prefix på statusmeddelanden.

### `brackets`

Hakparenteser runt prefixet på statusmeddelanden.

```toml
# Type: string
# Values: { left = "<any string>", right = "<any string>" }
# Default: { left = "", right = "" }

[buffer.status_message_prefix]
brackets = { left = "<", right = ">" }
```

## `text_input`

Anpassa textfältet i buffertar.

### `visibility`

Textfältets synlighet. När värdet är `"focused"` syns det bara när bufferten har fokus.

```toml
# Type: string
# Values: "always", "focused"
# Default: "always"

[buffer.text_input]
visibility = "always"
```

### `auto_format`

Styr om textfältet ska formatera inmatningen automatiskt. Som standard formateras text bara när kommandot `/format` används.

```toml
# Type: string
# Values: "disabled", "markdown", "all"
# Default: "disabled"

[buffer.text_input]
auto_format = "markdown"
```

> [!TIP]
> Tokenbaserad formatering ingår i `"all"`, utöver Markdown-formatering, vilket ger understrykning och färgformatering som `"markdown"` inte har.
> Läs mer om [textformatering](sv-Text-Formatting).

### `key_bindings`

Olika tangentbindningar för textfältet

```toml
# Type: string
# Values: "default", "emacs"
# Default: "emacs" on macOS, "default" for all other OSes

[buffer.text_input]
key_bindings = "emacs"
```

##### `emacs`

Emacs-varianten har följande bindningar:

> `ctrl+a`: Flytta markören till radens början
  `ctrl+e`: Flytta markören till radens slut
  `ctrl+b`: Flytta markören ett tecken bakåt
  `ctrl+f`: Flytta markören ett tecken framåt
  `ctrl+d`: Ta bort tecknet under markören
  `ctrl+k`: Ta bort från markören till radens slut
  `ctrl+u`: Ta bort från markören till radens början
  `ctrl+w`: Ta bort till början av ordet under markören
  `alt+b`: Flytta markören ett ord bakåt
  `alt+f`: Flytta markören ett ord framåt

> [!NOTE]
> Globala [kortkommandon](sv-Keyboard) går före. Avaktivera de som krockar (t.ex. sätt `command_bar = "unset"`).

### `kill_to_clipboard`

Om det är på flyttar vissa tangentbindningar borttagen (raderad) text till urklipp.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.text_input]
kill_to_clipboard = true
```

### `max_lines`

Högsta antal rader i en enskild inmatning.
Om [`multiline`](https://ircv3.net/specs/extensions/multiline) stöds av servern används det, annars skickas meddelanden ett och ett med [`send_line_delay`](#send_line_delay) millisekunder mellan dem.
Om [`upload_long_paste`](#upload_long_paste) är på, filhost är på och den inklistrade texten överskrider `max_lines` eller serverns multilinegräns laddas den i stället upp som en textfil.

> [!WARNING]
> I många IRC-communityn ogillas det att skicka flera rader i snabb följd (och det kan vara ett bannbart brott). Ta hänsyn till communityns normer när du använder den här funktionen

```toml
# Type: integer
# Values: > 0
# Default: 5

[buffer.text_input]
max_lines = 5
```

### `send_line_delay`

Fördröjning (millisekunder) mellan varje rad när flera rader skickas. När servern inte stöder SAFERATE kan meddelanden fördröjas längre på grund av [skydd mot översvämning](sv-Servers#anti_flood).

```toml
# Type: integer
# Values: >= 0
# Default: 100

[buffer.text_input]
send_line_delay = 100
```

### `upload_long_paste`

Om filhost är på laddas inklistrad text automatiskt upp som en textfil när den annars skulle göra att meddelandefältet överskrider [`max_lines`](#max_lines) eller serverns multilinegräns.
Den inklistrade texten ersätts med en länk till den uppladdade filen i meddelandefältet.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.text_input]
upload_long_paste = false
```

### `persist`

Om det är på sparas osända meddelanden på disk.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.text_input]
persist = true
```

### `autocomplete`

Anpassa autokomplettering.

#### `order_by`

Den ordning autokompletteringen använder för att välja bland matchande användare.

- `"recent"`: Autokomplettera användare efter deras senaste meddelande i kanalen. Användaren med det senaste meddelandet kompletteras först, sedan allt äldre meddelanden. Användare utan sedda meddelanden matchas sist, i den ordning som `sort_direction` anger.
- `"alpha"`: Autokomplettera användare utifrån alfabetisk ordning bland möjliga träffar. Ordningen är stigande/fallande beroende på `sort_direction`.

```toml
# Type: string
# Values: "alpha", "recent"
# Default: "recent"

[buffer.text_input.autocomplete]
order_by = "recent"
```

#### `sort_direction`

Sorteringsriktning vid alfabetisk autokomplettering.

- `"asc"`: stigande alfabetisk ordning (a→ö)
- `"desc"`: fallande alfabetisk ordning (ö→a)

```toml
# Type: string
# Values: "asc", "desc"
# Default: "asc"

[buffer.text_input.autocomplete]
sort_direction = "asc"
```

#### `completion_suffixes`

Anger vilket suffix som läggs till efter autokomplettering. Det första alternativet gäller när ett nick kompletteras i början av en mening. Det andra gäller när det kompletteras mitt i en mening.

```toml
# Type: array of 2 strings
# Values: array of 2 strings
# Default: [": ", " "]

[buffer.text_input.autocomplete]
completion_suffixes = [": ", " "]
```

#### `include_ignored`

Ta med ignorerade nick i autokomplettering av nick. Ignoreringsfilter döljer fortfarande deras meddelanden (och skrivstatus).

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.text_input.autocomplete]
include_ignored = false
```

### `nickname`

Anpassa nicket till vänster om textfältet

#### `enabled`

Visa ditt eget nick bredvid textfältet

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.text_input.nickname]
enabled = true
```

#### `show_access_levels`

Visa åtkomstnivå(er) framför nicket (`@`, `+`, `~` osv.).

```toml
# Type: string
# Values: "all", "highest", or "none"
# Default: "highest"

[buffer.text_input.nickname]
show_access_level = "highest"
```

## `typing`

Skrivinställningar för kanal- och querybuffertar.

### `font_size`

Styr teckenstorleken på skrivindikatorn. Det justerar också höjden på skrivraden när den visas, och den reserverade utfyllnaden längst ner när `style = "padded"`.

```toml
# Type: integer
# Values: positive integers
# Default: not set
# When omitted, Woggle uses the main configured font size.

[buffer.typing]
font_size = 12
```

### `style`

Styr hur skrivindikatorn använder vertikalt utrymme.

```toml
# Type: string
# Values: "padded", "popped"
# Default: "popped"

[buffer.typing]
style = "padded"
```

### `share`

Styr om Woggle delar din skrivstatus med andra användare.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.typing]
share = false
```

### `show`

Styr om Woggle visar skrivstatus från andra användare.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.typing]
show = true
```

### `animation`

Ställ in de animerade punkterna som visas bredvid skrivindikatorns text.

#### `enabled`

Styr om de animerade punkterna visas.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.typing.animation]
enabled = true
```

#### `size`

Styr storleken på de animerade skrivpunkterna. Om den inte är satt används `typing.font_size * 0.33`.

```toml
# Type: integer
# Values: positive integers
# Default: not set

[buffer.typing.animation]
size = 12
```

## `timestamp`

Anpassa hur tidsstämplar visas i en buffert.

### `format`

Styr tidsstämpelns format. Det förväntade formatet är [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html).

```toml
# Type: string
# Values: any valid strftime string
# Default: "%R"

[buffer.timestamp]
format = "%R"
```

### `context_menu_format`

Styr formatet som visas i en tidsstämpels snabbmeny. Det förväntade formatet är [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html).

```toml
# Type: string
# Values: any valid strftime string
# Default: "%x"

[buffer.timestamp]
context_menu_format = "%x"
```

### `copy_format`

Styr formatet som används när tidsstämpeln kopieras till urklipp från dess snabbmeny. Det förväntade formatet är [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html). Om det inte är satt kopieras tidsstämpeln som [datum och tid i UTC med utökat format enligt ISO 8601:2004(E) 4.3.2 med millisekundsprecision](https://en.wikipedia.org/wiki/ISO_8601), vilket också används i IRCv3.

```toml
# Type: string
# Values: any valid strftime string or not set
# Default: not set

[buffer.timestamp]
copy_format = "%Y-%m-%d %H:%M:%S"
```

### `brackets`

Hakparenteser runt tidsstämplar.

```toml
# Type: string
# Values: { left = "<any string>", right = "<any string>" }
# Default: { left = "", right = "" }

[buffer.timestamp]
brackets = { left = "[", right = "]" }
```

### `locale`

Språkinställning (locale) som används när tidsstämplar formateras, för strftime-format som ger språkspecifik utdata (t.ex. `%x`, `%X`, `%a` osv.). Om den inte anges väljs locale automatiskt, med POSIX-locale som reserv om systemets locale inte kan avgöras. Vilka locales som stöds bestäms av [`enum Locale` i craten `pure-rust-locales`](https://docs.rs/pure-rust-locales/latest/pure_rust_locales/enum.Locale.html).

```toml
# Type: string
# Values: IETF BCP 47 language tags
# Default: not set

[buffer.timestamp]
locale = "POSIX"
```

### `hide_consecutive`

Dölj tidsstämpeln för flera meddelanden i rad från samma användare.

Om värdet anges som `{ smart = integer }` döljs tidsstämpeln bara när
det förra meddelandet är från samma användare och skickades inom `smart` sekunder.

```toml
# Type: boolean
# Values: true, false, or { smart = integer }
# Default: false

[buffer.timestamp.hide_consecutive]
enabled = true

# hide if the previous message was from the same user and sent within 2m of the current message
[buffer.timestamp.hide_consecutive]
enabled = { smart = 120 }
```

## `url`

Anpassa hur URL:er beter sig i buffertar

### `prompt_before_open`

Fråga innan en hyperlänk öppnas.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.url]
prompt_before_open = true
```

## `redaction`

Anpassa hur borttagna meddelanden (redacted) beter sig i buffertar

### `display`

Hur borttagna meddelanden visas i bufferten. Om de visas som `"dimmed"` visas meddelandet dämpat och anledningen till borttagningen kan ses i ett verktygstips. Om de visas som `"redacted"` ersätts meddelandet med anledningen till borttagningen, och det borttagna meddelandet kan visas genom att klicka på det.

```toml
# Type: string
# Values: "none", "dimmed", "redacted"
# Default: "none"

[buffer.redaction]
display = "dimmed"
```

## `reply`

Anpassa hur svarsförhandsvisningar visas i en buffert.

### `enabled`

Visa svarsförhandsvisningar ovanför meddelanden som är svar.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply]
enabled = true
```

### `show_icon`

Visa en svarsikon bredvid svar

```toml
# Type: bool
# Values: true, false
# Default: false

[buffer.reply]
show_icon = true
```

### `icon_size`

Storlek på svarsikonen.

```toml
# Type: float
# Values: positive floats
# Default: 10.0

[buffer.reply]
icon_size = 12.0
```

### `insert_nick`

När du svarar på `alice` infogas `alice: ` i början av inmatningen.

Det är användbart för klienter som inte stöder svar, eftersom svaret annars kanske inte highlightas.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply]
insert_nick = false
```

### `highlight_hovered_message`

När du håller muspekaren över ett svar highlightas målmeddelandet om det syns i bufferten. Det går före verktygstipset.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply]
highlight_hovered_message = false
```

### `hide_redundant_nicks`

När ett svarsmeddelande börjar med `alice: ` och riktas till samma nick döljs den inledande omnämningen i texten.

```
┌── <alice> hi bob
<bob> alice: hello, alice
```

blir

```
┌── <alice> hi bob
<bob> hello, alice
```

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply]
hide_redundant_nicks = false
```

### `tooltip`

#### `enabled`

Visa ett verktygstips när du håller muspekaren över ett svar.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply.tooltip]
enabled = false
```

#### `delay`

Fördröjning i millisekunder innan verktygstipset visas.

```toml
# Type: integer
# Values: non-negative integer
# Default: 500

[buffer.reply.tooltip]
delay = 0
```

#### `max_width`

Största bredd på verktygstipset vid hovring i pixlar.

```toml
# Type: float
# Values: positive float
# Default: 500.0

[buffer.reply.tooltip]
max_width = 400.0
```

#### `max_chars`

Högsta antal tecken som visas innan texten kortas av. Sätt `0` för att stänga av.

```toml
# Type: integer
# Values: non-negative integer
# Default: 1024

[buffer.reply.tooltip]
max_chars = 0
```
