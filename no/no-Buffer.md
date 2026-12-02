# Buffer

*Oversatt fra [engelsk](no-Buffer). Rediger gjerne på GitHub.*

Bufferinnstillinger for Woggle.

## `line_spacing`

Innstilling som styrer mellomrommet mellom meldinger i buffere

```toml
# Type: integer
# Values: positive integers
# Default: 0

[buffer]
line_spacing = 4
```

## `scroll_position_on_open`

Rulleposisjonen i bufferen når den åpnes.

```toml
# Type: string
# Values: "oldest-unread", "newest"
# Default: "oldest-unread"

[buffer]
scroll_position_on_open = "newest"
```

## `backlog_separator`

Tilpass når skillelinjen for historikk (backlog) vises i en buffer

### `hide_when_all_read`

Skjul skillelinjen for historikk når alle meldingene i bufferen er markert som lest.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.backlog_separator]
hide_when_all_read = true
```

### `text`

Sett teksten på skillelinjen for historikk, eller slå den av

```toml
# Type: boolean or string
# Values: boolean or any string
# Default: true

[buffer.backlog_separator]
text = false
```

## `channel`

Kanalspesifikke innstillinger

### `channel_name_casing`

Endre store og små bokstaver i kanalnavnet i tittelen på kanalpanet.

```toml
# Type: string (optional)
# Values: "lowercase"
# Default: not set (channel name displayed as-is)

[buffer.channel]
channel_name_casing = "lowercase"
```

### `message`

Meldingsinnstillinger i en kanalbuffer.

#### `show_emoji_reacts`

Om emoji-reaksjoner skal vises på meldinger (hvis [IRCv3 React](https://ircv3.net/specs/client-tags/react) støttes av serveren).

```toml
# Type: boolean
# Values: "true", "false"
# Default: "true"

[buffer.channel.message]
show_emoji_reacts = true
```

#### `max_reaction_display`

Maksimalt antall tegn som er synlige for brukeren (Unicode grafemklynger) i en reaksjon.
Hvis en reaksjon overskrider denne verdien, kortes visningen ned til de første `max_reaction_display` grafemklyngene.

```toml
# Type: integer
# Values: positive integers
# Default: 5

[buffer.channel.message]
max_reaction_display = 5
```

#### `max_reaction_chars`

Maksimalt antall tegn som er synlige for brukeren (Unicode grafemklynger) i en reaksjon.
Hvis en reaksjon overskrider denne verdien, lagres den ikke.

```toml
# Type: integer
# Values: positive integers
# Default: 64

[buffer.channel.message]
max_reaction_chars = 64
```

### `nicklist`

Innstillinger for nikklisten i en kanalbuffer.

#### `alignment`

Horisontal justering av nicker.

```toml
# Type: string
# Values: "left", "right"
# Default: "left"

[buffer.channel.nicklist]
alignment = "left"
```

#### `enabled`

Styrer om nikklisten skal vises som standard.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.channel.nicklist]
enabled = true
```

#### `position`

Posisjonen til nikklisten i panet.

```toml
# Type: string
# Values: "left", "right"
# Default: "left"

[buffer.channel.nicklist]
position = "right"
```

#### `show_access_levels`

Vis tilgangsnivå(er) foran nicker (`@`, `+`, `~` osv.).

```toml
# Type: string
# Values: "all", "highest", or "none"
# Default: "highest"

[buffer.channel.nicklist]
show_access_levels = "all"
```

#### `show_bot_icon`

Vis et ikon ved siden av nicker til brukere som er identifisert som boter.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.channel.nicklist]
show_bot_icon = true
```

#### `truncate`

Kort ned nicker i nikklisten til en maksimal lengde. Har ingen effekt når [`buffer.channel.nicklist.width`](#width) er satt. Hvis den ikke er satt, brukes [`buffer.nickname.truncate`](#truncate-1).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.channel.nicklist]
truncate = 10
```

#### `width`

Overstyr bredden på nikklisten i piksler.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.channel.nicklist]
width = 150
```

#### `scrollbar`

Rullefelt i nikklisten

<a name="nicklist-scrollbar-hidden"></a>
##### `hidden`

Om rullefeltet er skjult.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.channel.nicklist.scrollbar]
hidden = false
```

<a name="nicklist-scrollbar-width"></a>
##### `width`

Bredden på rullefeltet i nikklisten.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[buffer.channel.nicklist.scrollbar]
width = 5
```

<a name="nicklist-scrollbar-scroller-width"></a>
##### `scroller_width`

Bredden på rullehåndtaket i rullefeltet i nikklisten.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[buffer.channel.nicklist.scrollbar]
scroller_width = 5
```

### `topic_banner`

Innstillinger for emnebanneret (topic) i en kanalbuffer.

#### `enabled`

Styrer om emnebanneret skal vises som standard.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.channel.topic_banner]
enabled = true
```

#### `max_lines`

Antall synlige linjer før du må rulle i emnebanneret.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 2

[buffer.channel.topic_banner]
max_lines = 2
```

## `chathistory`

Innstillinger for IRCv3-utvidelsen [`chathistory`](https://ircv3.net/specs/extensions/chathistory)

### `infinite_scroll`

Be automatisk om eldre historikk når du ruller til toppen av en kanal-/querybuffer

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.chathistory]
infinite_scroll = true
```

## `commands`

Kommandoinnstillinger.

### `show_description`

Vis eller skjul beskrivelsen av en kommando

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands]
show_description = true
```

### `aliases`

Definer egne aliaser for skråstrekkommandoer.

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

Bruk `$1` til `$9` for å sette inn posisjonsargumenter. En bindestrek etter
argumentnummeret (f.eks. `$1-`) betyr at alle argumentene som følger
også tas med i argumentet. For eksempel utvides `/topic our new topic`
for aliaset definert som `topic = "/topic #woggle $1-"` til
`/topic #woggle our new topic`.

Valgfrie argumenter er også mulig med `?`, f.eks. `$1?`. Merk at
du ikke kan ha påkrevde argumenter etter valgfrie argumenter.

Du kan også bruke plassholdere som kjenner konteksten:

- `$nick` setter inn din nåværende nick.
- `$channel` setter inn navnet på den aktive kanalen.
- `$server` setter inn navnet på den aktive serveren.

Aliaser må defineres med utgangspunkt i eksisterende skråstrekkommandoer, så for å
sende en vanlig melding må kommandoen `/msg` (eller tilsvarende, som
`/plain`/`/format`) brukes. For eksempel `welcome =
"/msg $channel welcome to IRC $1, enjoy your stay!"`.

- Aliaser har forrang over innebygde kommandoer med samme navn.
- Aliaser utvides bare én gang. Aliaser utvider ikke andre aliaser.

### `exec`

Sett opp `/exec`.

> [!WARNING]
> `/exec` kjører en lokal skallkommando på maskinen din. Slå det på bare hvis du stoler på kommandoene du tenker å kjøre.

Se [guiden om Exec-kommandoen](no-Exec-Command) for noen enkle eksempler.

#### `enabled`

Slå på `/exec`.
Når det er slått av, viser `/exec` en feilmelding i stedet for å kjøre skallkommandoen.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.commands.exec]
enabled = false
```

#### `timeout`

Tid i sekunder å vente før `/exec` avbrytes på grunn av tidsavbrudd.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[buffer.commands.exec]
timeout = 5
```

#### `max_output_bytes`

Maksimalt antall byte fra stdout som godtas fra `/exec`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 4096

[buffer.commands.exec]
max_output_bytes = 4096
```

### `sysinfo`

Velg hvilke deler av systeminformasjonen som vises når du bruker kommandoen `/sysinfo`

#### `cpu`

Vis CPU-informasjon (prosessormerke og modell)

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
cpu = true
```

#### `memory`

Vis minneinformasjon

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
memory = true
```

#### `gpu`

Vis informasjon om skjermkortet (adapter og backend)

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
gpu = true
```

#### `os`

Vis informasjon om operativsystemet (versjon og kjerne)

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
os = true
```

#### `uptime`

Vis oppetid for systemet

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.commands.sysinfo]
uptime = true
```

### `quit`

Sett opp kommandoen `QUIT`

#### `default_reason`

Standardbegrunnelse ved avslutning (fra serveren)

```toml
# Type: String
# Values: string value
# Default: ""

[buffer.commands.quit]
default_reason = "See you later all!"
```

### `part`

Sett opp kommandoen `PART`

#### `default_reason`

Standardbegrunnelse når du forlater en kanal

```toml
# Type: String
# Values: string value
# Default: ""

[buffer.commands.part]
default_reason = "I'll be back!"
```

## `date_separators`

Tilpass hvordan datoskilletegn vises i en buffer

### `format`

Styrer datoformatet. Formatet som forventes er [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html).

```toml
# Type: string
# Values: any valid strftime string
# Default: "%A, %B %-d"

[buffer.date_separators]
format = "%A, %B %-d"
```

### `show`

Vis datoskilletegn.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.date_separators]
show = true
```

## `emojis`

Emoji-innstillinger.

```toml
[buffer.emojis]
show_picker = true
skin_tone = "default"
auto_replace = true
```

### `show_picker`

Vis emoji-velgeren når du skriver `:shortcode:` i tekstfeltet.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.emojis]
show_picker = true
```

### `skin_tone`

Hudtonen som velges når du velger en emoji.

```toml
# Type: string
# Values: "default", "light", "medium-light", "medium", "medium-dark", "dark"
# Default: "default"

[buffer.emojis]
skin_tone = "default"
```

### `auto_replace`

Erstatt `:shortcode:` i tekstfeltet automatisk med den tilsvarende emojien.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.emojis]
auto_replace = true
```

### `characters_to_trigger_picker`

Minste antall tegn etter `:` som kreves for at emoji-velgeren skal vises.
F.eks. viser `:D` ikke emoji-velgeren med mindre `characters_to_trigger_picker` er mindre enn eller lik `1`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 2

[buffer.emojis]
characters_to_trigger_picker = 2
```

## `internal_messages`

Interne meldinger er meldinger som sendes fra Woggle selv.

### `default`

Standardinnstillinger som brukes for alle interne meldinger når det ikke er oppgitt en egen verdi for den aktuelle typen intern melding.

#### `enabled`

Styrer om interne meldinger er slått på som standard.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.internal_messages.default]
enabled = true
```

#### `smart`

Som standard vises en intern melding bare hvis den ble mottatt innenfor den angitte tiden (sekunder).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.internal_messages.default]
smart = 180
```

### `error`

Interne meldinger som regnes som «feil», for eksempel når en forbindelse ble brutt, eller tilkoblingen til serveren mislyktes.

#### `enabled`

Styrer om denne typen interne meldinger er slått på.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.internal_messages.error]
enabled = true
```

#### `smart`

Vis en intern melding bare hvis den ble mottatt innenfor den angitte tiden (sekunder).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.internal_messages.error]
smart = 180
```

### `success`

Interne meldinger som regnes som «suksess», for eksempel når en forbindelse ble gjenopprettet, eller tilkoblingen til en server lyktes.

#### `enabled`

Styrer om denne typen interne meldinger er slått på.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.internal_messages.success]
enabled = true
```

#### `smart`

Vis en intern melding bare hvis den ble mottatt innenfor den angitte tiden (sekunder).

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.internal_messages.success]
smart = 180
```

## `mark_as_read`

Når en buffer skal markeres som lest

### `on_application_exit`

Når programmet avsluttes (alle buffere, åpne eller lukkede, markeres som lest når programmet avsluttes).

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.mark_as_read]
on_application_exit = false
```

### `on_buffer_close`

Når en buffer lukkes (en buffer regnes som lukket når den erstattes, eller hvis den er åpen når programmet avsluttes). Hvis den er satt til `"scrolled-to-bottom"`, markeres en buffer bare som lest hvis den er rullet helt ned når den lukkes (altså hvis de nyeste meldingene er synlige).

```toml
# Type: boolean
# Values: true, false, "scrolled-to-bottom"
# Default: "scrolled-to-bottom"

[buffer.mark_as_read]
on_buffer_close = "scrolled-to-bottom"
```

### `on_scroll_to_bottom`

Når du ruller til bunnen av en buffer.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.mark_as_read]
on_scroll_to_bottom = true
```

### `on_message_sent`

Når du sender en melding til bufferen.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.mark_as_read]
on_message_sent = true
```

### `on_message`

Markerer som lest når Woggle har fokus og en ny melding kommer inn i en buffer som er rullet helt ned. Hvis `"focused"`, får bare bufferen som har fokus nye meldinger markert som lest, mens `"open"` markerer meldinger som lest for alle åpne buffere.

```toml
# Type: boolean
# Values: "focused", "open", "none"
# Default: "focused"

[buffer.mark_as_read]
on_message = "open"
```

## `close`

Bivirkninger når buffere lukkes.

### `query`

Hva som skjer når du lukker/erstatter et pane med en querybuffer.
- `"keep"`: ikke lukk queryen når panet lukkes eller erstattes med et annet
- `"close-pane"`: når panet lukkes, lukkes også queryen (når panet erstattes, lukkes ikke queryen)
- `"close-buffer"`: når panet lukkes eller erstattes, lukkes også queryen

```toml
# Type: string
# Values: "close-pane", "close-buffer", "keep"
# Default: "keep"

[buffer.close]
query = "keep"
```

## `nickname`

Tilpass hvordan nicker vises i en buffer.

### `alignment`

Horisontal justering av nicker.

```toml
# Type: string
# Values: "left", "right", "top"
# Default: "left"

[buffer.nickname]
alignment = "right"
```

### `away`

Styrer utseendet til nicker som er borte.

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

Parenteser rundt nicker.

```toml
# Type: string
# Values: { left = "<any string>", right = "<any string>" }
# Default: { left = "", right = "" }

[buffer.nickname]
brackets = { left = "<", right = ">" }
```

### `color`

Nickfarger i all nick-relatert brukergrensesnitt, blant annet kanalmeldinger, nikklister og nick-relaterte kontroller. `"unique"` lager farger ved å variere fargetonen (hue) tilfeldig, mens metningen og lysheten fra temaets nickfarge beholdes. `{ palette = [...] }` gir hver nick en av de oppgitte hex-fargene.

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

Sett farger for bestemte nicker eller nickmønstre. Hvis flere regler
treffer, brukes den første regelen. Nicklister skiller ikke mellom store og små bokstaver
som standard. Sett `case_insensitive = false` for å treffe nøyaktig skrivemåte.

Disse fargene erstatter metadatafarger for nicker og standard [`color`](#color).
Stilene for borte og av nett gjelder fortsatt.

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

Styrer fargen på nicker som er av nett. Kan kombinere en fargekilde med demping (samme alfavalg som [`away`](#away)). Etiketten «(Offline)» er uavhengig av denne innstillingen.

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

Vis tilgangsnivå(er) foran nicker (`@`, `+`, `~` osv.).

```toml
# Type: string
# Values: "all", "highest", or "none"
# Default: "highest"

[buffer.nickname]
show_access_levels = "none"
```

### `show_bot_icon`

Vis et ikon ved siden av nicker til brukere som er identifisert som boter.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.nickname]
show_bot_icon = true
```

### `shown_status`

Hvilken status som skal vises (av innstillingene `away` eller `offline`): brukerens nåværende status (`"current"`) eller statusen på det tidspunktet meldingen ble sendt (`"historical"`).

```toml
# Type: string or object
# Values: "current" or "historical"
# Default: "current"
[buffer.nickname]
shown_status = "current"
```

### `truncate`

Kort ned nicker i bufferen til en maksimal lengde

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.nickname]
truncate = 10
```

### `hide_consecutive`

Skjul nicken hvis påfølgende meldinger er fra samme bruker.

> [!WARNING]
> `hide_consecutive` fungerer ikke sammen med `alignment = "top"` .

#### `enabled`

Hvis den er angitt som `{ smart = integer }`, skjules nicken for påfølgende meldinger
som er fra samme bruker og hver ligger innenfor `smart` sekunder fra hverandre.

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

Vis nicker etter meldinger med synlig bilde- eller lenkeforhåndsvisning.
Merk: har ingen effekt når `enabled = false`.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.nickname.hide_consecutive]
show_after_previews = true
```

## server_messages

Servermeldinger er meldinger som sendes fra en IRC-server.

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

| **Hendelsestype**     | **Beskrivelse**                                                                                                           |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `away`                | Meldingen er et automatisk svar på en direktemelding, sendt når en bruker er borte                                        |
| `change_host`         | Meldingen sendes når en bruker endrer vert (host)                                                                         |
| `change_mode`         | Meldingen sendes når en modus settes                                                                                      |
| `change_nick`         | Meldingen sendes når en bruker bytter nick                                                                                |
| `change_topic`        | Meldingen sendes når emnet (topic) i en kanal endres (eller emnet etterspørres med /topic)                                |
| `invite`              | Meldingen sendes når en bruker inviteres til en kanal                                                                     |
| `join`                | Meldingen sendes når en bruker går inn i en kanal                                                                         |
| `join_topic`          | Meldingen sendes når klienten går inn i en kanal (inkluderer ikke meldingen som sendes når emnet endres)                  |
| `kick`                | Meldingen sendes når en bruker kickes fra en kanal                                                                        |
| `monitored_offline`   | Meldingen sendes når en overvåket bruker går av nett                                                                      |
| `monitored_online`    | Meldingen sendes når en overvåket bruker kommer på nett                                                                   |
| `part`                | Meldingen sendes når en bruker forlater en kanal                                                                          |
| `quit`                | Meldingen sendes når en bruker lukker forbindelsen til en kanal eller server                                              |
| `request_topic`       | Meldingen er svaret på en `/topic`-forespørsel om emnet i kanalen                                                         |
| `standard_reply_fail` | Meldingen sendes når en kommando/funksjon mislykkes, eller det er en feil med økten                                       |
| `standard_reply_note` | Meldingen sendes når det finnes informasjon om en kommando/funksjon eller økten                                           |
| `standard_reply_warn` | Meldingen sendes når det finnes tilbakemelding om en kommando/funksjon eller økten                                        |
| `wallops`             | Meldingen sendes av operatorer til alle brukere med modus +w på nettverket                                                |
| `default`             | Pseudotype som gir reserveinnstillinger for når en bestemt hendelsestype ikke er satt opp                                 |

#### `enabled`

Styrer om denne typen servermeldinger er slått på. Hvis den er satt til `false`, kan de mottatte meldingene fortsatt vises senere når den settes til `true`. For `join_topic` spesielt: hvis den er satt til `"drop"`, utelates meldingen helt fra kanalhistorikken (ikke bare skjult).

```toml
# Type: boolean
# Values: true, false
# Default: true (except for join_topic, which is "drop", and change_host, which is false)

[buffer.server_messages.<server_message>]
enabled = true
```

#### `smart`

| **Hendelsestype**     | **Oppførsel**                                                                                                            |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `away`                | Vis bare hvis en `away`-melding ikke er vist innenfor det angitte tidsrommet (sekunder) før den nye `away`-meldingen     |
| alle andre typer      | Vis bare servermeldingen hvis brukeren har sendt en melding innenfor det angitte tidsrommet (sekunder) før servermeldingen |

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[buffer.server_messages.<server_message>]
smart = 180
```

#### `exclude`

[Ekskluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der servermeldingen
skjules. Inkluderingsbetingelser har forrang over ekskluderingsbetingelser.
Du kan også ekskludere alle betingelser ved å sette verdien til `"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: user, channel, & server inclusion/exclusion conditions
# Default: not set

[buffer.server_messages.<server_message>]
exclude = "*"
```

#### `include`

[Inkluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der servermeldingen
vises. Servermeldinger vises under alle betingelser (når de er slått på)
med mindre de er eksplisitt ekskludert, så denne innstillingen er bare relevant sammen med
innstillingen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: user, channel, & server inclusion/exclusion conditions
# Default: not set

[buffer.server_messages.<server_message>]
include = { channels = ["#woggle"] }
```

#### `dimmed`

Demp servermeldingen. Enten automatisk ut fra tekst-/bakgrunnsfarger (ved å sette den til `true`), eller angi en dempingsverdi i området `0.0` (gjennomsiktig) til `1.0` (ingen demping).

```toml
# Type: bool or float
# Values: true, false, or float
# Default: by type, see table

[buffer.server_messages.<server_message>]
dimmed = true
```

> [!NOTE]
> | **Hendelsestype**      | **Standard** |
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

Om en melding av denne typen setter bufferen i ulest-tilstand.

```toml
# Type: bool
# Values: true, false
# Default: by type, see table

[buffer.server_messages.<server_message>]
triggers_unread = true
```

> [!NOTE]
> | **Hendelsestype**      | **Standard** |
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

Juster hvor mye informasjon som vises om et brukernavn i servermeldinger. Hvis du velger `"short"`, vises bare nicken. Hvis du velger `"full"`, vises nick, brukernavn og vertsnavn (hvis tilgjengelig).

> [!NOTE]
> Ikke alle servermeldinger bruker denne innstillingen.

```toml
# Type: string
# Values: "full", "short"
# Default: "full"

[buffer.server_messages.<server_message>]
username_format = "full"
```

### `condense`

Slå sammen flere påfølgende servermeldinger til én forkortet melding.

#### `messages`

 Meldingstype(r) som skal slås sammen. Støttede typer:

| **Hendelsestype** | **Symbol** |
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

Fargen og skriftstilen på symbolene hentes fra temainnstillingen for den hendelsestypen. Det anbefales å angi farger for de sammenslåtte meldingene i [temaet](no-Themes). De fargene brukes til forkortelsene i de sammenslåtte meldingene. For eksempel kan disse temainnstillingene legges til:

```toml
[buffer.server_messages]
join = "#efff95"
part = "#ff6b77"
quit = "#ff6b77"
```

#### `dimmed`

Demp sammenslåtte meldinger. Enten automatisk ut fra tekst-/bakgrunnsfarger (ved å sette den til `true`), eller angi en dempingsverdi i området `0.0` (gjennomsiktig) til `1.0` (ingen demping).

```toml
# Type: boolean or float
# Values: true, false, or float
# Default: true

[buffer.server_messages.condense]
dimmed = true
```

#### `format`

Hvordan sammenslåtte meldinger formateres:

- `"brief"`: Vis bare endringer i kanalens tilstand. Hvis en bruker går inn og så ut igjen, vises ingen melding. Hvis en bruker går inn, ut og så inn igjen, vises det at brukeren gikk inn i kanalen (`+`).
- `"detailed"`: Ta med meldinger som ikke endrer kanalens tilstand, men vis ikke gjentatte hendelser. Hvis en bruker går inn og så ut, vises en sammenslått melding med begge hendelsene (`+-`). Men hvis en bruker går inn og ut mange ganger på rad, vises det bare at brukeren gikk ut og kom inn igjen (altså fortsatt `+-`).
- `"full"`: Ta med alle meldinger i den sammenslåtte meldingen. Hvis en bruker går inn og ut tre ganger, vises et symbol for hver hendelse (`+-+-+-`).
- `"summary"`: Ta med et sammendrag av hendelsene, med samme håndtering av gjentatte hendelser som `"detailed"`. Par av inn-ut telles som brukere som «dukket innom», og par av ut-inn som brukere som «smatt ut».

```toml
# Type: string
# Values: "brief", "detailed", "full", "summary"
# Default: "brief"

[buffer.server_messages.condense]
format = "full"
```

#### `icon`

Markørstil for sammenslåtte servermeldinger.

```toml
# Type: string
# Values: "none", "chevron", "dot"
# Default: "none"

[buffer.server_messages.condense]
icon = "chevron"
```

#### `max`

Maksimalt antall brukeroppføringer som vises i en sammenslått gruppe.

```toml
# Type: integer
# Default: not set (show all)

[buffer.server_messages.condense]
max = 20
```

#### `timestamp`

Styrer hvilket tidsstempel som vises for en sammenslått gruppe:

- `"range"`: Vis start- og sluttidspunkt som et intervall.
- `"start"`: Vis tidsstempelet til den første sammenslåtte meldingen.
- `"end"`: Vis tidsstempelet til den siste sammenslåtte meldingen.
- `"none"`: Ikke vis noe tidsstempel.

```toml
# Type: string
# Values: "range", "start", "end", "none"
# Default: "range"

[buffer.server_messages.condense]
timestamp = "end"
```

## `status_message_prefix`

Innstillinger for prefikset på statusmeldinger.

### `brackets`

Parenteser rundt prefikset på statusmeldinger.

```toml
# Type: string
# Values: { left = "<any string>", right = "<any string>" }
# Default: { left = "", right = "" }

[buffer.status_message_prefix]
brackets = { left = "<", right = ">" }
```

## `text_input`

Tilpass tekstfeltet i buffere.

### `visibility`

Synlighet for tekstfeltet. Når den er satt til `"focused"`, er det bare synlig når bufferen har fokus.

```toml
# Type: string
# Values: "always", "focused"
# Default: "always"

[buffer.text_input]
visibility = "always"
```

### `auto_format`

Styrer om tekstfeltet skal formatere teksten automatisk. Som standard formateres tekst bare når du bruker kommandoen `/format`.

```toml
# Type: string
# Values: "disabled", "markdown", "all"
# Default: "disabled"

[buffer.text_input]
auto_format = "markdown"
```

> [!TIP]
> Token-basert formatering er med i `"all"`, i tillegg til Markdown-formatering, og gir understreking og fargeformatering som `"markdown"` ikke har.
> Les mer om [tekstformatering](no-Text-Formatting).

### `key_bindings`

Ulike tastebindinger for tekstfeltet

```toml
# Type: string
# Values: "default", "emacs"
# Default: "emacs" on macOS, "default" for all other OSes

[buffer.text_input]
key_bindings = "emacs"
```

##### `emacs`

Emacs-varianten har disse bindingene:

> `ctrl+a`: Flytt markøren til begynnelsen av linjen
  `ctrl+e`: Flytt markøren til slutten av linjen
  `ctrl+b`: Flytt markøren ett tegn bakover
  `ctrl+f`: Flytt markøren ett tegn fremover
  `ctrl+d`: Slett tegnet under markøren
  `ctrl+k`: Slett fra markøren til slutten av linjen
  `ctrl+u`: Slett fra markøren til begynnelsen av linjen
  `ctrl+w`: Slett til begynnelsen av ordet under markøren
  `alt+b`: Flytt markøren ett ord bakover
  `alt+f`: Flytt markøren ett ord fremover

> [!NOTE]
> Globale [hurtigtaster](no-Keyboard) har forrang. Fjern de som kolliderer (f.eks. sett `command_bar = "unset"`).

### `kill_to_clipboard`

Hvis den er slått på, flytter enkelte tastebindinger slettet tekst til utklippstavlen.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.text_input]
kill_to_clipboard = true
```

### `max_lines`

Maksimalt antall linjer i én enkelt inndata.
Hvis [`multiline`](https://ircv3.net/specs/extensions/multiline) støttes av serveren, brukes det. Ellers sendes meldingene enkeltvis, med [`send_line_delay`](#send_line_delay) millisekunder mellom dem.
Hvis [`upload_long_paste`](#upload_long_paste) er på, filehost er på og den limte teksten overskrider `max_lines` eller serverens multiline-grense, lastes den i stedet opp som en tekstfil.

> [!WARNING]
> I mange IRC-miljøer er det uønsket å sende flere linjer raskt etter hverandre (og kan gi ban). Ta hensyn til normene i miljøet når du bruker denne funksjonen

```toml
# Type: integer
# Values: > 0
# Default: 5

[buffer.text_input]
max_lines = 5
```

### `send_line_delay`

Ventetid (millisekunder) mellom hver linje når flere linjer sendes. Når serveren ikke støtter SAFERATE, kan meldinger bli forsinket lenger på grunn av [anti-flood-beskyttelse](no-Servers#anti_flood).

```toml
# Type: integer
# Values: >= 0
# Default: 100

[buffer.text_input]
send_line_delay = 100
```

### `upload_long_paste`

Hvis filehost er på, lastes limt tekst automatisk opp som en tekstfil når den ville fått meldingsfeltet til å overskride [`max_lines`](#max_lines) eller serverens multiline-grense.
Den limte teksten erstattes da med en lenke til den opplastede filen i meldingsfeltet.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.text_input]
upload_long_paste = false
```

### `persist`

Hvis den er slått på, lagres usendte meldinger på disk.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.text_input]
persist = true
```

### `autocomplete`

Tilpass autofullføring.

#### `order_by`

Rekkefølgen autofullføring bruker for å velge blant brukere som treffer.

- `"recent"`: Autofullfør brukere etter siste melding i kanalen. Brukeren med den nyeste meldingen fullføres først, deretter stadig eldre meldinger. Brukere uten sette meldinger kommer sist, i rekkefølgen angitt av `sort_direction`.
- `"alpha"`: Autofullfør brukere etter alfabetisk rekkefølge på mulige treff. Rekkefølgen er stigende/synkende ut fra `sort_direction`.

```toml
# Type: string
# Values: "alpha", "recent"
# Default: "recent"

[buffer.text_input.autocomplete]
order_by = "recent"
```

#### `sort_direction`

Sorteringsretning ved alfabetisk autofullføring.

- `"asc"`: stigende alfabetisk (a→z)
- `"desc"`: synkende alfabetisk (z→a)

```toml
# Type: string
# Values: "asc", "desc"
# Default: "asc"

[buffer.text_input.autocomplete]
sort_direction = "asc"
```

#### `completion_suffixes`

Setter hvilket suffiks som legges til etter autofullføring. Det første er for når en nick autofullføres i begynnelsen av en setning. Det andre er for når den autofullføres midt i en setning.

```toml
# Type: array of 2 strings
# Values: array of 2 strings
# Default: [": ", " "]

[buffer.text_input.autocomplete]
completion_suffixes = [": ", " "]
```

#### `include_ignored`

Ta med ignorerte nicker i autofullføring av nicker. Ignoreringsfiltre skjuler fortsatt meldingene deres (og skriving).

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.text_input.autocomplete]
include_ignored = false
```

### `nickname`

Tilpass nicken til venstre for tekstfeltet

#### `enabled`

Vis din egen nick ved siden av tekstfeltet

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.text_input.nickname]
enabled = true
```

#### `show_access_levels`

Vis tilgangsnivå(er) foran nicken (`@`, `+`, `~` osv.).

```toml
# Type: string
# Values: "all", "highest", or "none"
# Default: "highest"

[buffer.text_input.nickname]
show_access_level = "highest"
```

## `typing`

Innstillinger for skriveindikator i kanal- og querybuffere.

### `font_size`

Styrer skriftstørrelsen på skriveindikatoren. Dette justerer også høyden på skriveraden når den vises, og den reserverte avstanden nederst når `style = "padded"`.

```toml
# Type: integer
# Values: positive integers
# Default: not set
# When omitted, Woggle uses the main configured font size.

[buffer.typing]
font_size = 12
```

### `style`

Styrer hvordan skriveindikatoren bruker vertikal plass.

```toml
# Type: string
# Values: "padded", "popped"
# Default: "popped"

[buffer.typing]
style = "padded"
```

### `share`

Styrer om Woggle deler skrivestatusen din med andre brukere.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.typing]
share = false
```

### `show`

Styrer om Woggle viser skrivestatus fra andre brukere.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.typing]
show = true
```

### `animation`

Sett opp de animerte prikkene som vises ved siden av teksten i skriveindikatoren.

#### `enabled`

Styrer om de animerte prikkene vises.

```toml
# Type: boolean
# Values: true, false
# Default: true

[buffer.typing.animation]
enabled = true
```

#### `size`

Styrer størrelsen på de animerte skriveprikkene. Hvis den ikke er satt, brukes `typing.font_size * 0.33`.

```toml
# Type: integer
# Values: positive integers
# Default: not set

[buffer.typing.animation]
size = 12
```

## `timestamp`

Tilpass hvordan tidsstempler vises i en buffer.

### `format`

Styrer formatet på tidsstempelet. Formatet som forventes er [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html).

```toml
# Type: string
# Values: any valid strftime string
# Default: "%R"

[buffer.timestamp]
format = "%R"
```

### `context_menu_format`

Styrer formatet som vises i kontekstmenyen til et tidsstempel. Formatet som forventes er [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html).

```toml
# Type: string
# Values: any valid strftime string
# Default: "%x"

[buffer.timestamp]
context_menu_format = "%x"
```

### `copy_format`

Styrer formatet som brukes når tidsstempelet kopieres til utklippstavlen fra kontekstmenyen. Formatet som forventes er [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html). Hvis det ikke er satt, kopieres tidsstempelet som [dato og klokkeslett i UTC med utvidet format ISO 8601:2004(E) 4.3.2 med millisekunds presisjon](https://en.wikipedia.org/wiki/ISO_8601), slik det brukes i IRCv3.

```toml
# Type: string
# Values: any valid strftime string or not set
# Default: not set

[buffer.timestamp]
copy_format = "%Y-%m-%d %H:%M:%S"
```

### `brackets`

Parenteser rundt tidsstempler.

```toml
# Type: string
# Values: { left = "<any string>", right = "<any string>" }
# Default: { left = "", right = "" }

[buffer.timestamp]
brackets = { left = "[", right = "]" }
```

### `locale`

Locale (språk- og regioninnstilling) som brukes når tidsstempler formateres, for strftime-formater som gir locale-spesifikke utdata (f.eks. `%x`, `%X`, `%a` osv.). Hvis den ikke er angitt, settes locale automatisk, med POSIX-locale som reserve hvis systemets locale ikke kan fastslås. Støttede locales bestemmes av [`enum Locale` i crate-en `pure-rust-locales`](https://docs.rs/pure-rust-locales/latest/pure_rust_locales/enum.Locale.html).

```toml
# Type: string
# Values: IETF BCP 47 language tags
# Default: not set

[buffer.timestamp]
locale = "POSIX"
```

### `hide_consecutive`

Skjul tidsstempelet for påfølgende meldinger fra samme bruker.

Hvis den er angitt som `{ smart = integer }`, skjules tidsstempelet bare når
forrige melding er fra samme bruker og ble sendt innenfor `smart` sekunder.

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

Tilpass hvordan URL-er oppfører seg i buffere

### `prompt_before_open`

Spør før en hyperlenke åpnes.

```toml
# Type: boolean
# Values: true, false
# Default: false

[buffer.url]
prompt_before_open = true
```

## `redaction`

Tilpass hvordan redigerte bort (redacted) meldinger oppfører seg i buffere

### `display`

Hvordan meldinger som er redigert bort vises i bufferen. Hvis de vises som `"dimmed"`, vises meldingen dempet, og begrunnelsen for fjerningen kan ses i et verktøytips. Hvis de vises som `"redacted"`, erstattes meldingen med begrunnelsen for fjerningen, og den fjernede meldingen kan vises ved å klikke på meldingen.

```toml
# Type: string
# Values: "none", "dimmed", "redacted"
# Default: "none"

[buffer.redaction]
display = "dimmed"
```

## `reply`

Tilpass hvordan forhåndsvisninger av svar vises i en buffer.

### `enabled`

Vis forhåndsvisning av svar over meldinger som er svar.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply]
enabled = true
```

### `show_icon`

Vis et svarikon ved siden av svar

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

Når du svarer til `alice`, settes `alice: ` inn i begynnelsen av inndatafeltet.

Dette er nyttig for klienter som ikke støtter svar, siden meldingen ellers kanskje ikke blir uthevet hos dem.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply]
insert_nick = false
```

### `highlight_hovered_message`

Når du holder musepekeren over et svar, utheves målmeldingen hvis den er synlig i bufferen. Dette har forrang over verktøytipset.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply]
highlight_hovered_message = false
```

### `hide_redundant_nicks`

Når en svarmelding starter med `alice: ` og er rettet til den samme nicken, skjules den innledende omtalen i teksten.

```
┌── <alice> hi bob
<bob> alice: hello, alice
```

blir til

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

Vis et verktøytips når du holder musepekeren over et svar.

```toml
# Type: bool
# Values: true, false
# Default: true

[buffer.reply.tooltip]
enabled = false
```

#### `delay`

Ventetid i millisekunder før verktøytipset vises.

```toml
# Type: integer
# Values: non-negative integer
# Default: 500

[buffer.reply.tooltip]
delay = 0
```

#### `max_width`

Maksimal bredde på verktøytipset i piksler.

```toml
# Type: float
# Values: positive float
# Default: 500.0

[buffer.reply.tooltip]
max_width = 400.0
```

#### `max_chars`

Maksimalt antall tegn som vises før teksten kortes ned. Sett til `0` for å slå av.

```toml
# Type: integer
# Values: non-negative integer
# Default: 1024

[buffer.reply.tooltip]
max_chars = 0
```
