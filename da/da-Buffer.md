# Buffer

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Buffer)

Bufferindstillinger for Woggle.

## `line_spacing`

Indstilling til at styre afstanden mellem beskeder i buffere

```toml
# Type: integer
# Values: positive integers
# Default: 0

[buffer]
line_spacing = 4
```

## `scroll_position_on_open`

Rulleposition i bufferen, når den åbnes.

```toml
# Type: string
# Values: "oldest-unread", "newest"
# Default: "oldest-unread"

[buffer]
scroll_position_on_open = "newest"
```

## `backlog_separator`

Tilpas, hvornår backlog-skillelinjen vises i en buffer

### `hide_when_all_read`

Skjul backlog-skillelinjen, når alle beskeder i bufferen er markeret som læst.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.backlog_separator]
hide_when_all_read = true
```

### `text`

Angiv teksten på backlog-skillelinjen, eller slå den fra

```toml
# Type: boolean or string
# Values: boolean or any string
# Default: true

[buffer.backlog_separator]
text = false
```

## `channel`

Kanalspecifikke indstillinger

### `channel_name_casing`

Ændr store/små bogstaver i kanalnavnet i kanalrudens titel.

```toml
# Type: string (optional)
# Values: "lowercase"
# Default: not set (channel name displayed as-is)

[buffer.channel]
channel_name_casing = "lowercase"
```

### `message`

Beskedindstillinger i en kanalbuffer.

#### `show_emoji_reacts`

Om emoji-reaktioner på beskeder skal vises (hvis [IRCv3 React](https://ircv3.net/specs/client-tags/react) understøttes af serveren).

```toml
# Type: boolean
# Values: "true", "false"
# Default: "true"

[buffer.channel.message]
show_emoji_reacts = true
```

#### `max_reaction_display`

Maksimalt antal brugersynlige tegn (Unicode-grafemklynger) i en reaktion.
Hvis en reaktion overstiger denne værdi, afkortes visningen til de første `max_reaction_display` grafemklynger.

```toml
# Type: integer
# Values: positive integers
# Default: 5

[buffer.channel.message]
max_reaction_display = 5
```

#### `max_reaction_chars`

Maksimalt antal brugersynlige tegn (Unicode-grafemklynger) i en reaktion.
Hvis en reaktion overstiger denne værdi, bliver den ikke gemt.

```toml
# Type: integer
# Values: positive integers
# Default: 64

[buffer.channel.message]
max_reaction_chars = 64
```

### `nicklist`

Niklisteindstillinger i en kanalbuffer.

#### `alignment`

Vandret justering af nicks.

```toml
# Type: string
# Values: "left", "right"
# Default: "left"

[buffer.channel.nicklist]
alignment = "left"
```

#### `enabled`

Styr, om niklisten som standard skal vises.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.channel.nicklist]
enabled = true
```

#### `position`

Niklistens placering i ruden.

```toml
# Type: string
# Values: "left", "right"
# Default: "left"

[buffer.channel.nicklist]
position = "right"
```

#### `show_access_levels`

Vis adgangsniveau(er) foran nicks (`@`, `+`, `~` osv.).

```toml
# Type: string
# Values: "all", "highest", or "none"
# Default: "highest"

[buffer.channel.nicklist]
show_access_levels = "all"
```

#### `show_bot_icon`

Vis et ikon ved siden af nicks på brugere, der er identificeret som bots.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.channel.nicklist]
show_bot_icon = true
```

#### `truncate`

Afkort nicks i niklisten til en maksimal længde. Har ingen virkning, når [`buffer.channel.nicklist.width`](#width) er sat. Hvis den ikke er sat, bruges [`buffer.nickname.truncate`](#truncate-1).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.channel.nicklist]
truncate = 10
```

#### `width`

Overskriv niklistens bredde i pixels.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.channel.nicklist]
width = 150
```

#### `scrollbar`

Rullebjælke i niklisten

<a name="nicklist-scrollbar-hidden"></a>
##### `hidden`

Om rullebjælken er skjult.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.channel.nicklist.scrollbar]
hidden = false
```

<a name="nicklist-scrollbar-width"></a>
##### `width`

Rullebjælkens bredde i niklisten.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[buffer.channel.nicklist.scrollbar]
width = 5
```

<a name="nicklist-scrollbar-scroller-width"></a>
##### `scroller_width`

Bredden på rullebjælkens skyder i niklisten.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[buffer.channel.nicklist.scrollbar]
scroller_width = 5
```

### `topic_banner`

Indstillinger for emnebanneret i en kanalbuffer.

#### `enabled`

Styr, om emnebanneret som standard skal vises.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.channel.topic_banner]
enabled = true
```

#### `max_lines`

Antal synlige linjer i emnebanneret, før du skal rulle.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 2

[buffer.channel.topic_banner]
max_lines = 2
```

## `chathistory`

Indstillinger for IRCv3-udvidelsen [`chathistory`](https://ircv3.net/specs/extensions/chathistory)

### `infinite_scroll`

Anmod automatisk om ældre historik, når du ruller til toppen af en kanal-/query-buffer

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.chathistory]
infinite_scroll = true
```

## `commands`

Kommandoindstillinger.

### `show_description`

Vis eller skjul beskrivelsen af en kommando

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands]
show_description = true
```

### `aliases`

Definér egne aliasser for skråstregskommandoer.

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

Brug `$1` til `$9` til at indsætte positionsargumenter.  En bindestreg efter
argumentnummeret (f.eks. `$1-`) betyder, at alle efterfølgende argumenter
også medtages i argumentet; for eksempel udvides `/topic our new topic`
for aliasset `topic = "/topic #woggle $1-"` til
`/topic #woggle our new topic`.

Valgfrie argumenter er også mulige med et `?`, f.eks. `$1?`. Bemærk, at
du ikke kan have obligatoriske argumenter efter valgfrie argumenter.

Du kan også bruge kontekstbevidste pladsholdere:

- `$nick` indsætter dit nuværende nick.
- `$channel` indsætter navnet på den aktive kanal.
- `$server` indsætter navnet på den aktive server.

Aliasser skal angives med udgangspunkt i eksisterende skråstregskommandoer, så for at
sende en almindelig besked skal kommandoen `/msg` (eller en tilsvarende, f.eks.
`/plain`/`/format`) bruges.  For eksempel `welcome =
"/msg $channel welcome to IRC $1, enjoy your stay!"`.

- Aliasser har forrang over indbyggede kommandoer med samme navn.
- Aliasudvidelse sker kun én gang; aliasser udvider ikke andre aliasser.

### `exec`

Konfigurer `/exec`.

> [!WARNING]
> `/exec` kører en lokal shell-kommando på din maskine. Aktivér den kun, hvis du stoler på de kommandoer, du har tænkt dig at køre.

Se [Exec Command-guiden](da-Exec-Command) for et par enkle eksempler.

#### `enabled`

Aktivér `/exec`.
Når den er slået fra, viser indsendelse af `/exec` en fejl i stedet for at køre shell-kommandoen.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.commands.exec]
enabled = false
```

#### `timeout`

Tid i sekunder, før `/exec` timer ud.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[buffer.commands.exec]
timeout = 5
```

#### `max_output_bytes`

Maksimalt antal bytes fra stdout, der accepteres fra `/exec`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 4096

[buffer.commands.exec]
max_output_bytes = 4096
```

### `sysinfo`

Konfigurer, hvilke systemoplysninger der vises, når kommandoen `/sysinfo` bruges

#### `cpu`

Vis CPU-oplysninger (processormærke og -model)

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
cpu = true
```

#### `memory`

Vis hukommelsesoplysninger

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
memory = true
```

#### `gpu`

Vis oplysninger om grafikkortet (adapter og backend)

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
gpu = true
```

#### `os`

Vis oplysninger om operativsystemet (version og kerne)

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
os = true
```

#### `uptime`

Vis systemets oppetid

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
uptime = true
```

### `quit`

Konfigurer kommandoen `QUIT`

#### `default_reason`

Standardårsag ved afslutning (fra server)

```toml
# Type: String
# Values: string value
# Default: ""

[buffer.commands.quit]
default_reason = "See you later all!"
```

### `part`

Konfigurer kommandoen `PART`

#### `default_reason`

Standardårsag ved forladelse (af kanal)

```toml
# Type: String
# Values: string value
# Default: ""

[buffer.commands.part]
default_reason = "I'll be back!"
```

## `date_separators`

Tilpas, hvordan datoskillelinjer vises i en buffer

### `format`

Styrer datoformatet. Det forventede format er [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html).

```toml
# Type: string
# Values: any valid strftime string
# Default: "%A, %B %-d"

[buffer.date_separators]
format = "%A, %B %-d"
```

### `show`

Vis datoskillelinjer.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.date_separators]
show = true
```

## `emojis`

Emoji-indstillinger.

```toml
[buffer.emojis]
show_picker = true
skin_tone = "default"
auto_replace = true
```

### `show_picker`

Vis emoji-vælgeren, når du skriver `:shortcode:` i tekstinputtet.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.emojis]
show_picker = true
```

### `skin_tone`

Hudfarve, der vælges, når en emoji vælges.

```toml
# Type: string
# Values: "default", "light", "medium-light", "medium", "medium-dark", "dark"
# Default: "default"

[buffer.emojis]
skin_tone = "default"
```

### `auto_replace`

Erstat automatisk `:shortcode:` i tekstinputtet med den tilsvarende emoji.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.emojis]
auto_replace = true
```

### `characters_to_trigger_picker`

Mindste antal tegn efter `:`, der kræves, for at emoji-vælgeren vises.
F.eks. viser `:D` ikke emoji-vælgeren, medmindre `characters_to_trigger_picker` er mindre end eller lig med `1`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 2

[buffer.emojis]
characters_to_trigger_picker = 2
```

## `internal_messages`

Interne beskeder er beskeder, der sendes fra Woggle selv.

### `default`

Standardindstillinger, som bruges for alle interne beskeder, når der ikke er angivet en specifik værdi for den pågældende type intern besked.

#### `enabled`

Styr, om interne beskeder som standard er aktiveret.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.internal_messages.default]
enabled = true
```

#### `smart`

Vis som standard kun en intern besked, hvis den er modtaget inden for den angivne tid (sekunder).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.internal_messages.default]
smart = 180
```

### `error`

Interne beskeder, der betragtes som en «fejl», f.eks. når forbindelsen blev afbrudt, eller når forbindelsen til serveren mislykkedes.

#### `enabled`

Styr, om denne type interne beskeder er aktiveret.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.internal_messages.error]
enabled = true
```

#### `smart`

Vis kun en intern besked, hvis den er modtaget inden for den angivne tid (sekunder).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.internal_messages.error]
smart = 180
```

### `success`

Interne beskeder, der betragtes som en «succes», f.eks. når en forbindelse blev genoprettet, eller når der blev oprettet forbindelse til en server.

#### `enabled`

Styr, om denne type interne beskeder er aktiveret.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.internal_messages.success]
enabled = true
```

#### `smart`

Vis kun en intern besked, hvis den er modtaget inden for den angivne tid (sekunder).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.internal_messages.success]
smart = 180
```

## `mark_as_read`

Hvornår en buffer skal markeres som læst

### `on_application_exit`

Når programmet afsluttes (alle buffere, åbne som lukkede, markeres som læst, når programmet afsluttes).

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.mark_as_read]
on_application_exit = false
```

### `on_buffer_close`

Når en buffer lukkes (en buffer regnes som lukket, når den erstattes, eller hvis den er åben, når programmet afsluttes).  Hvis den er sat til `"scrolled-to-bottom"`, markeres en buffer kun som læst, hvis den er rullet i bund, når den lukkes (dvs. hvis de nyeste beskeder er synlige).

```toml
# Type: boolean
# Values: true, false, "scrolled-to-bottom"
# Default: "scrolled-to-bottom"

[buffer.mark_as_read]
on_buffer_close = "scrolled-to-bottom"
```

### `on_scroll_to_bottom`

Når der rulles til bunden af en buffer.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.mark_as_read]
on_scroll_to_bottom = true
```

### `on_message_sent`

Når der sendes en besked til bufferen.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.mark_as_read]
on_message_sent = true
```

### `on_message`

Markerer som læst, når Woggle har fokus, og en ny besked ankommer i en buffer, der er rullet i bund.  Med `"focused"` markeres nye beskeder kun som læst i den buffer, der har fokus, mens `"open"` markerer beskeder som læst i enhver åben buffer.

```toml
# Type: boolean
# Values: "focused", "open", "none"
# Default: "focused"

[buffer.mark_as_read]
on_message = "open"
```

## `close`

Bivirkninger ved lukning af buffere.

### `query`

Hvad der sker, når en rude med en query-buffer lukkes eller erstattes.
- `"keep"`: luk ikke queryen, når dens rude lukkes eller erstattes af en anden
- `"close-pane"`: når ruden lukkes, lukkes queryen også (når ruden erstattes, lukkes queryen ikke)
- `"close-buffer"`: når ruden lukkes eller erstattes, lukkes queryen også

```toml
# Type: string
# Values: "close-pane", "close-buffer", "keep"
# Default: "keep"

[buffer.close]
query = "keep"
```

## `nickname`

Tilpas, hvordan nicks vises i en buffer.

### `alignment`

Vandret justering af nicks.

```toml
# Type: string
# Values: "left", "right", "top"
# Default: "left"

[buffer.nickname]
alignment = "right"
```

### `away`

Styrer udseendet af nicks, der er væk (away).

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

Parenteser omkring nicks.

```toml
# Type: string
# Values: { left = "<any string>", right = "<any string>" }
# Default: { left = "", right = "" }

[buffer.nickname]
brackets = { left = "<", right = ">" }
```

### `color`

Nickfarver i hele nick-brugerfladen, herunder kanalbeskeder, niklister og nickrelaterede kontroller. `"unique"` genererer farver ved at randomisere farvetonen, mens mætning og lysstyrke bevares fra temaets nickfarve. `{ palette = [...] }` giver hvert nick en af de angivne hex-farver.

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

Angiv farver for bestemte nicks eller nickmønstre. Hvis mere end én regel
passer, bruges den første regel. Nicklister ignorerer store og små bogstaver
som standard. Sæt `case_insensitive = false` for at matche den præcise stavemåde.

Disse farver erstatter nickmetadatafarver og standardværdien [`color`](#color).
Away- og offline-stilarter gælder stadig.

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

Styrer farven på offline nicks. Kan kombinere en farvekilde med dæmpning (samme alpha-valg som [`away`](#away)). Mærkaten «(Offline)» er uafhængig af denne indstilling.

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

Vis adgangsniveau(er) foran nicks (`@`, `+`, `~` osv.).

```toml
# Type: string
# Values: "all", "highest", or "none"
# Default: "highest"

[buffer.nickname]
show_access_levels = "none"
```

### `show_bot_icon`

Vis et ikon ved siden af nicks på brugere, der er identificeret som bots.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.nickname]
show_bot_icon = true
```

### `shown_status`

Hvilken status der skal angives (af enten indstillingen `away` eller `offline`): brugerens nuværende status (`"current"`) eller deres status på det tidspunkt, beskeden blev sendt (`"historical"`).

```toml
# Type: string or object
# Values: "current" or "historical"
# Default: "current"
[buffer.nickname]
shown_status = "current"
```

### `truncate`

Afkort nicks i bufferen til en maksimal længde

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.nickname]
truncate = 10
```

### `hide_consecutive`

Skjul nicket, hvis på hinanden følgende beskeder er fra samme bruger.

> [!WARNING]
> `hide_consecutive` virker ikke sammen med `alignment = "top"`.

#### `enabled`

Hvis den er angivet som `{ smart = integer }`, skjules nicket for på hinanden følgende beskeder,
der er fra samme bruger og hver sendt inden for `smart` sekunder af hinanden.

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

Vis nicks efter beskeder med synlige billed- eller linkforhåndsvisninger.
Bemærk: har ingen virkning, når `enabled = false`.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.nickname.hide_consecutive]
show_after_previews = true
```

## server_messages

Serverbeskeder er beskeder, der sendes fra en IRC-server.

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

| **Hændelsestype**     | **Beskrivelse**                                                                                                           |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `away`                | Beskeden er et automatisk svar på en direkte besked, sendt når en bruger er væk                                           |
| `change_host`         | Sendes, når en bruger skifter vært                                                                                        |
| `change_mode`         | Sendes, når en tilstand (mode) sættes                                                                                     |
| `change_nick`         | Sendes, når en bruger skifter nick                                                                                        |
| `change_topic`        | Sendes, når en kanals emne ændres (eller emnet efterspørges via /topic)                                                   |
| `invite`              | Sendes, når en bruger inviteres til en kanal                                                                              |
| `join`                | Sendes, når en bruger går ind i en kanal                                                                                  |
| `join_topic`          | Sendes, når klienten går ind i en kanal (omfatter ikke beskeden, der sendes, når emnet ændres)                            |
| `kick`                | Sendes, når en bruger bliver kicket fra en kanal                                                                          |
| `monitored_offline`   | Sendes, når en overvåget bruger går offline                                                                               |
| `monitored_online`    | Sendes, når en overvåget bruger går online                                                                                |
| `part`                | Sendes, når en bruger forlader en kanal                                                                                   |
| `quit`                | Sendes, når en bruger lukker forbindelsen til en kanal eller server                                                       |
| `request_topic`       | Beskeden er svaret på en `/topic`-forespørgsel om kanalens emne                                                           |
| `standard_reply_fail` | Sendes, når en kommando/funktion fejler, eller der er en fejl med sessionen                                               |
| `standard_reply_note` | Sendes, når der er information om en kommando/funktion eller session                                                      |
| `standard_reply_warn` | Sendes, når der er tilbagemelding om en kommando/funktion eller session                                                   |
| `wallops`             | Sendes af operatører til alle brugere med mode +w på netværket                                                            |
| `default`             | Pseudotype, der giver reserveindstillinger, når en bestemt hændelsestype ikke er konfigureret                             |

#### `enabled`

Styr, om denne type serverbesked er aktiveret; hvis den er sat til `false`, kan de modtagne beskeder stadig vises, når den senere sættes til `true`.  Især for `join_topic`: hvis den er sat til `"drop"`, udelades beskeden helt fra kanalhistorikken (ikke blot skjult).

```toml
# Type: boolean
# Values: true, false
# Default: true (except for join_topic, which is "drop", and change_host, which is false)

[buffer.server_messages.<server_message>]
enabled = true
```

#### `smart`

| **Hændelsestype**     | **Adfærd**                                                                                                               |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `away`                | Vis kun, hvis en `away`-besked ikke er blevet vist inden for det angivne tidsrum (sekunder) før den nye `away`-besked    |
| alle andre typer      | Vis kun serverbeskeden, hvis brugeren har sendt en besked inden for det angivne tidsrum (sekunder) før serverbeskeden    |

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.server_messages.<server_message>]
smart = 180
```

#### `exclude`

[Eksklusionsbetingelser](da-Inclusion-Exclusion-Conditions), hvor serverbeskeden
skjules. Inklusionsbetingelser har forrang over eksklusionsbetingelser. Du kan også
udelukke alle betingelser ved at sætte den til `"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: user, channel, & server inclusion/exclusion conditions
# Default: not set

[buffer.server_messages.<server_message>]
exclude = "*"
```

#### `include`

[Inklusionsbetingelser](da-Inclusion-Exclusion-Conditions), hvor serverbeskeden
vises. Serverbeskeder vises under alle betingelser (når de er aktiveret),
medmindre de udtrykkeligt er udelukket, så denne indstilling er kun relevant i kombination med
indstillingen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: user, channel, & server inclusion/exclusion conditions
# Default: not set

[buffer.server_messages.<server_message>]
include = { channels = ["#woggle"] }
```

#### `dimmed`

Dæmp serverbeskeden.  Enten automatisk ud fra tekst-/baggrundsfarver (ved at sætte den til `true`), eller angiv en dæmpningsværdi i intervallet `0.0` (gennemsigtig) til `1.0` (ingen dæmpning).

```toml
# Type: bool or float
# Values: true, false, or float
# Default: by type, see table

[buffer.server_messages.<server_message>]
dimmed = true
```

> [!NOTE]
> | **Hændelsestype**      | **Standard** |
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

Om en besked af denne type udløser en ulæst-tilstand for bufferen.

```toml
# Type: bool
# Values: true, false
# Default: by type, see table

[buffer.server_messages.<server_message>]
triggers_unread = true
```

> [!NOTE]
> | **Hændelsestype**      | **Standard** |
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

Justér mængden af oplysninger, der vises om et brugernavn i serverbeskeder. Hvis du vælger `"short"`, vises kun nicket. Hvis du vælger `"full"`, vises nick, brugernavn og værtsnavn (hvis tilgængeligt).

> [!NOTE]
> Ikke alle serverbeskeder bruger denne indstilling.

```toml
# Type: string
# Values: "full", "short"
# Default: "full"

[buffer.server_messages.<server_message>]
username_format = "full"
```

### `condense`

Slå flere på hinanden følgende serverbeskeder sammen til én forkortet besked.

#### `messages`

Beskedtype(r), der skal slås sammen. Understøttede typer:

| **Hændelsestype** | **Symbol** |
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

Symbolernes farve og skriftstil hentes fra temaindstillingen for den pågældende hændelsestype. Det anbefales, at du angiver farver til de sammenslåede beskeder i dit [tema](da-Themes).  Disse farver bruges til forkortelserne i de sammenslåede beskeder.  Du kan for eksempel tilføje disse temaindstillinger:

```toml
[buffer.server_messages]
join = "#efff95"
part = "#ff6b77"
quit = "#ff6b77"
```

#### `dimmed`

Dæmp sammenslåede beskeder.  Enten automatisk ud fra tekst-/baggrundsfarver (ved at sætte den til `true`), eller angiv en dæmpningsværdi i intervallet `0.0` (gennemsigtig) til `1.0` (ingen dæmpning).

```toml
# Type: boolean or float
# Values: true, false, or float
# Default: true

[buffer.server_messages.condense]
dimmed = true
```

#### `format`

Sådan formateres sammenslåede beskeder:

- `"brief"`:  Vis kun ændringer i kanalens tilstand.  Hvis en bruger kommer ind og så går igen, vises ingen besked.  Hvis en bruger kommer ind, går og kommer ind igen, vises, at vedkommende kom ind i kanalen (`+`).
- `"detailed"`: Medtag beskeder, der ikke ændrer kanalens tilstand, men vis ikke gentagne hændelser.  Hvis en bruger kommer ind og så går, vises en sammenslået besked med begge hændelser (`+-`).  Men hvis en bruger kommer ind og går mange gange i træk, angives kun, at vedkommende gik og kom ind igen (dvs. stadig `+-`).
- `"full"`:  Medtag alle beskeder i den sammenslåede besked.  Hvis en bruger kommer ind og går tre gange, vises et symbol for hver hændelse (`+-+-+-`).
- `"summary"`:  Medtag et resumé af hændelserne med `"detailed"`-håndtering af gentagne hændelser. Par af ind-ud tælles som brugere, der «kiggede ind», og par af ud-ind som brugere, der «smuttede ud».

```toml
# Type: string
# Values: "brief", "detailed", "full", "summary"
# Default: "brief"

[buffer.server_messages.condense]
format = "full"
```

#### `icon`

Markørstil for sammenslåede serverbeskeder.

```toml
# Type: string
# Values: "none", "chevron", "dot"
# Default: "none"

[buffer.server_messages.condense]
icon = "chevron"
```

#### `max`

Maksimalt antal brugerposter, der vises i en sammenslået gruppe.

```toml
# Type: integer
# Default: not set (show all)

[buffer.server_messages.condense]
max = 20
```

#### `timestamp`

Styrer, hvilket tidsstempel der vises for en sammenslået gruppe:

- `"range"`: Vis start- og sluttidsstempel som et interval.
- `"start"`: Vis tidsstemplet for den første sammenslåede besked.
- `"end"`: Vis tidsstemplet for den sidste sammenslåede besked.
- `"none"`: Vis ikke noget tidsstempel.

```toml
# Type: string
# Values: "range", "start", "end", "none"
# Default: "range"

[buffer.server_messages.condense]
timestamp = "end"
```

## `status_message_prefix`

Indstillinger for præfikset på statusbeskeder.

### `brackets`

Parenteser omkring præfikset på statusbeskeder.

```toml
# Type: string
# Values: { left = "<any string>", right = "<any string>" }
# Default: { left = "", right = "" }

[buffer.status_message_prefix]
brackets = { left = "<", right = ">" }
```

## `text_input`

Tilpas tekstinputtet i buffere.

### `visibility`

Tekstinputtets synlighed. Når den er sat til `"focused"`, er den kun synlig, når bufferen har fokus.

```toml
# Type: string
# Values: "always", "focused"
# Default: "always"

[buffer.text_input]
visibility = "always"
```

### `auto_format`

Styr, om tekstinputtet automatisk skal formatere input. Som standard formateres tekst kun, når kommandoen `/format` bruges.

```toml
# Type: string
# Values: "disabled", "markdown", "all"
# Default: "disabled"

[buffer.text_input]
auto_format = "markdown"
```

> [!TIP]
> Token-baseret formatering er inkluderet i `"all"` ud over Markdown-formatering, som giver understregning og farveformatering, som `"markdown"` ikke gør.
> Læs mere om [tekstformatering](da-Text-Formatting).

### `key_bindings`

Forskellige tastebindinger til tekstinputtet

```toml
# Type: string
# Values: "default", "emacs"
# Default: "emacs" on macOS, "default" for all other OSes

[buffer.text_input]
key_bindings = "emacs"
```

##### `emacs`

Emacs-varianten har følgende bindinger:

> `ctrl+a`: Flyt markøren til begyndelsen af linjen
  `ctrl+e`: Flyt markøren til slutningen af linjen
  `ctrl+b`: Flyt markøren ét tegn tilbage
  `ctrl+f`: Flyt markøren ét tegn frem
  `ctrl+d`: Slet tegnet under markøren
  `ctrl+k`: Slet fra markøren til slutningen af linjen
  `ctrl+u`: Slet fra markøren til begyndelsen af linjen
  `ctrl+w`: Slet til begyndelsen af ordet under markøren
  `alt+b`: Flyt markøren ét ord tilbage
  `alt+f`: Flyt markøren ét ord frem

> [!NOTE]
> Globale [tastaturgenveje](da-Keyboard) har forrang. Fjern dem, der kolliderer (f.eks. sæt `command_bar = "unset"`).

### `kill_to_clipboard`

Hvis aktiveret, flytter visse tastebindinger afkortet (slettet) tekst til udklipsholderen.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.text_input]
kill_to_clipboard = true
```

### `max_lines`

Maksimalt antal linjer i ét input.
Hvis [`multiline`](https://ircv3.net/specs/extensions/multiline) understøttes af serveren, bruges den; ellers sendes beskederne enkeltvis med [`send_line_delay`](#send_line_delay) millisekunder imellem.
Hvis [`upload_long_paste`](#upload_long_paste) er aktiveret, filhosting er aktiveret, og den indsatte tekst overstiger `max_lines` eller serverens multiline-grænse, uploades den i stedet som en tekstfil.

> [!WARNING]
> I mange IRC-fællesskaber er det ilde set at sende flere linjer hurtigt efter hinanden (og kan give udelukkelse); vær opmærksom på fællesskabets normer, når du bruger denne funktion

```toml
# Type: integer
# Values: > 0
# Default: 5

[buffer.text_input]
max_lines = 5
```

### `send_line_delay`

Forsinkelse (millisekunder) mellem hver linje, når der sendes flere linjer.  Når serveren ikke understøtter SAFERATE, kan beskeder blive forsinket yderligere på grund af [anti-flood-beskyttelse](da-Servers#anti_flood).

```toml
# Type: integer
# Values: >= 0
# Default: 100

[buffer.text_input]
send_line_delay = 100
```

### `upload_long_paste`

Hvis filhosting er aktiveret, uploades indsat tekst automatisk som en tekstfil, når den ville få beskedinputtet til at overstige [`max_lines`](#max_lines) eller serverens multiline-grænse.
Den indsatte tekst erstattes med et link til den uploadede fil i beskedinputtet.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.text_input]
upload_long_paste = false
```

### `persist`

Hvis aktiveret, gemmes usendte beskeder på disken.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.text_input]
persist = true
```

### `autocomplete`

Tilpas autofuldførelse.

#### `order_by`

Rækkefølge, som autofuldførelse bruger til at vælge blandt matchende brugere.

- `"recent"`: Autofuldfør brugere efter deres seneste besked i kanalen;  brugeren med den nyeste besked fuldføres først, derefter stadig ældre beskeder.  Brugere uden sete beskeder matches til sidst, i den rækkefølge, `sort_direction` angiver.
- `"alpha"`: Autofuldfør brugere ud fra alfabetisk rækkefølge af mulige match.  Rækkefølgen er stigende/faldende afhængigt af `sort_direction`.

```toml
# Type: string
# Values: "alpha", "recent"
# Default: "recent"

[buffer.text_input.autocomplete]
order_by = "recent"
```

#### `sort_direction`

Sorteringsretning ved alfabetisk autofuldførelse.

- `"asc"`: stigende alfabetisk (a→z)
- `"desc"`: faldende alfabetisk (z→a)

```toml
# Type: string
# Values: "asc", "desc"
# Default: "asc"

[buffer.text_input.autocomplete]
sort_direction = "asc"
```

#### `completion_suffixes`

Angiver, hvilket suffiks der tilføjes efter autofuldførelse. Den første mulighed gælder, når et nick autofuldføres i begyndelsen af en sætning. Den anden gælder, når det autofuldføres midt i en sætning.

```toml
# Type: array of 2 strings
# Values: array of 2 strings
# Default: [": ", " "]

[buffer.text_input.autocomplete]
completion_suffixes = [": ", " "]
```

#### `include_ignored`

Medtag ignorerede nicks i autofuldførelse af nicks. Ignorér-filtre skjuler stadig deres beskeder (og skrivning).

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.text_input.autocomplete]
include_ignored = false
```

### `nickname`

Tilpas nicket til venstre for tekstinputtet

#### `enabled`

Vis eget nick ved siden af tekstinputfeltet

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.text_input.nickname]
enabled = true
```

#### `show_access_levels`

Vis adgangsniveau(er) foran nicket (`@`, `+`, `~` osv.).

```toml
# Type: string
# Values: "all", "highest", or "none"
# Default: "highest"

[buffer.text_input.nickname]
show_access_level = "highest"
```

## `typing`

Skriveindstillinger for kanal- og query-buffere.

### `font_size`

Styr skriftstørrelsen på skriveindikatoren. Dette justerer også højden på skriverækken, når den vises, og den reserverede afstand i bunden, når `style = "padded"`.

```toml
# Type: integer
# Values: positive integers
# Default: not set
# When omitted, Woggle uses the main configured font size.

[buffer.typing]
font_size = 12
```

### `style`

Styr, hvordan skriveindikatoren bruger lodret plads.

```toml
# Type: string
# Values: "padded", "popped"
# Default: "popped"

[buffer.typing]
style = "padded"
```

### `share`

Styr, om Woggle deler din skrivestatus med andre brugere.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.typing]
share = false
```

### `show`

Styr, om Woggle viser skrivestatus fra andre brugere.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.typing]
show = true
```

### `animation`

Konfigurer de animerede prikker, der vises ved siden af skriveindikatorens tekst.

#### `enabled`

Styr, om de animerede prikker vises.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.typing.animation]
enabled = true
```

#### `size`

Styr størrelsen på de animerede skriveprikker. Hvis den ikke er sat, bruger vi `typing.font_size * 0.33`.

```toml
# Type: integer
# Values: positive integers
# Default: not set

[buffer.typing.animation]
size = 12
```

## `timestamp`

Tilpas, hvordan tidsstempler vises i en buffer.

### `format`

Styrer tidsstempelformatet. Det forventede format er [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html).

```toml
# Type: string
# Values: any valid strftime string
# Default: "%R"

[buffer.timestamp]
format = "%R"
```

### `context_menu_format`

Styrer formatet, der vises i et tidsstempels kontekstmenu. Det forventede format er [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html).

```toml
# Type: string
# Values: any valid strftime string
# Default: "%x"

[buffer.timestamp]
context_menu_format = "%x"
```

### `copy_format`

Styrer formatet, der bruges, når tidsstemplet kopieres til udklipsholderen fra dets kontekstmenu. Det forventede format er [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html).  Hvis den ikke er sat, kopieres tidsstemplet som [dato og tidspunkt i UTC i udvidet format ISO 8601:2004(E) 4.3.2 med millisekunders præcision](https://en.wikipedia.org/wiki/ISO_8601), som det bruges i IRCv3.

```toml
# Type: string
# Values: any valid strftime string or not set
# Default: not set

[buffer.timestamp]
copy_format = "%Y-%m-%d %H:%M:%S"
```

### `brackets`

Parenteser omkring tidsstempler.

```toml
# Type: string
# Values: { left = "<any string>", right = "<any string>" }
# Default: { left = "", right = "" }

[buffer.timestamp]
brackets = { left = "[", right = "]" }
```

### `locale`

Landestandard (locale), der bruges ved formatering af tidsstempler, for strftime-formater, der giver landespecifikt output (f.eks. `%x`, `%X`, `%a` osv.).  Hvis den ikke er angivet, vælges landestandarden automatisk, med POSIX-landestandarden som reserve, hvis systemets landestandard ikke kan bestemmes.  Understøttede landestandarder bestemmes af [`enum Locale` i crate'en `pure-rust-locales`](https://docs.rs/pure-rust-locales/latest/pure_rust_locales/enum.Locale.html).

```toml
# Type: string
# Values: IETF BCP 47 language tags
# Default: not set

[buffer.timestamp]
locale = "POSIX"
```

### `hide_consecutive`

Skjul tidsstemplet for på hinanden følgende beskeder fra samme bruger.

Hvis den er angivet som `{ smart = integer }`, skjules tidsstemplet kun, når
den forrige besked er fra samme bruger og sendt inden for `smart` sekunder.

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

Tilpas, hvordan URL'er opfører sig i buffere

### `prompt_before_open`

Spørg, før et hyperlink åbnes.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.url]
prompt_before_open = true
```

## `redaction`

Tilpas, hvordan slettede (redacted) beskeder opfører sig i buffere

### `display`

Hvordan slettede beskeder vises i bufferen.  Hvis de vises som `"dimmed"`, vises beskeden dæmpet, og sletningsårsagen kan ses via et værktøjstip.  Hvis de vises som `"redacted"`, erstattes beskeden med sletningsårsagen, og den slettede besked kan vises ved at klikke på beskeden.

```toml
# Type: string
# Values: "none", "dimmed", "redacted"
# Default: "none"

[buffer.redaction]
display = "dimmed"
```

## `reply`

Tilpas, hvordan svarforhåndsvisninger vises i en buffer.

### `enabled`

Vis svarforhåndsvisninger over beskeder, der er svar.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply]
enabled = true
```

### `show_icon`

Vis et svarikon ved siden af svar

```toml
# Type: bool
# Values: true, false
# Default: false

[buffer.reply]
show_icon = true
```

### `icon_size`

Størrelsen på svarikonet.

```toml
# Type: float
# Values: positive floats
# Default: 10.0

[buffer.reply]
icon_size = 12.0
```

### `insert_nick`

Når du svarer til `alice`, indsættes `alice: ` i starten af inputtet.

Dette er nyttigt for klienter, der ikke understøtter svar, da de ellers måske ikke bliver fremhævet.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply]
insert_nick = false
```

### `highlight_hovered_message`

Når du holder musen over et svar, fremhæves målbeskeden, hvis den er synlig i bufferen. Dette har forrang over værktøjstippet.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply]
highlight_hovered_message = false
```

### `hide_redundant_nicks`

Når en svarbesked starter med `alice: ` og er rettet til netop det nick, skjules den indledende omtale i teksten.

```
┌── <alice> hi bob
<bob> alice: hello, alice
```

bliver til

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

Vis et værktøjstip, når du holder musen over et svar.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply.tooltip]
enabled = false
```

#### `delay`

Forsinkelse i millisekunder, før værktøjstippet vises.

```toml
# Type: integer
# Values: non-negative integer
# Default: 500

[buffer.reply.tooltip]
delay = 0
```

#### `max_width`

Maksimal bredde på hover-værktøjstippet i pixels.

```toml
# Type: float
# Values: positive float
# Default: 500.0

[buffer.reply.tooltip]
max_width = 400.0
```

#### `max_chars`

Maksimalt antal tegn, der vises, før teksten afkortes. Sæt til `0` for at slå fra.

```toml
# Type: integer
# Values: non-negative integer
# Default: 1024

[buffer.reply.tooltip]
max_chars = 0
```
