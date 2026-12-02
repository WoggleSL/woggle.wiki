<!-- markdownlint-disable MD033 -->

# Notifikationer

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Notifications)

Tilpas og aktivér notifikationer.

```toml
[notifications]
direct_message = { sound = "peck", show_toast = true }

[notifications.highlight]
sound = "dong"
exclude = { users = ["NickServ"], channels = ["#woggle"] }
```

## Typer

Følgende notifikationer er tilgængelige:

| Navn                    | Beskrivelse                                                    | Indhold      |
| ----------------------- | -------------------------------------------------------------- | ------------ |
| `channel`               | Udløses, når en besked modtages i en kanal                     | Beskedtekst  |
| `connected`             | Udløses, når der oprettes forbindelse til en server            | Ingen        |
| `direct_message`        | Udløses, når en direkte besked modtages                        | Beskedtekst  |
| `disconnected`          | Udløses, når forbindelsen til en server afbrydes               | Ingen        |
| `file_transfer_request` | Udløses, når en anmodning om filoverførsel modtages            | Filnavn      |
| `highlight`             | Udløses, når du fremhæves i en buffer eller får svar           | Beskedtekst  |
| `monitored_online`      | Udløses, når en bruger, du overvåger, er online                | Ingen        |
| `monitored_offline`     | Udløses, når en bruger, du overvåger, er offline               | Ingen        |
| `reconnected`           | Udløses, når forbindelsen til en server genoprettes            | Ingen        |
| `reaction`              | Udløses, når en anden bruger reagerer på din besked            | Beskedtekst  |

> [!NOTE]
>
> `channel` er en liste af tabeller, hvor hver post er en notifikation for én
> kanal. For eksempel viser følgende en toast-notifikation for hver
> besked i `#woggle`:
>
> ```toml
> [notifications.channel."#woggle"]
> show_toast = true
> # these two options will restrict the notifications to a server named "Libera"
> exclude = "*"
> include = { servers = ["Libera"] }
> ```
>

## Indbyggede lyde

Følgende tabel viser alle tilgængelige indbyggede lyde

| Lydnavn    | Forhåndsvisning                                                               |
| ---------- | ----------------------------------------------------------------------------- |
| `bloop`    | [bloop.ogg](sounds/bloop.ogg)   |
| `bonk`     | [bonk.ogg](sounds/bonk.ogg)    |
| `dong`     | [dong.ogg](sounds/dong.ogg)    |
| `drop`     | [drop.ogg](sounds/drop.ogg)    |
| `peck`     | [peck.ogg](sounds/peck.ogg)    |
| `ring`     | [ring.ogg](sounds/ring.ogg)    |
| `sing`     | [sing.ogg](sounds/sing.ogg)    |
| `squeak`   | [squeak.ogg](sounds/squeak.ogg)  |
| `tweep`    | [tweep.ogg](sounds/tweep.ogg)   |
| `whistle`  | [whistle.ogg](sounds/whistle.ogg) |
| `zone`     | [zone.ogg](sounds/zone.ogg)    |

## `sound`

Notifikationslyd. Understøtter både indbyggede lyde og eksterne lydfiler
(`mp3`, `ogg`, `flac` eller `wav` placeret i mappen `sounds` i
[konfigurationsmappen](da-Configuration#mappe)).

Når flere lyde er angivet, vælger Woggle tilfældigt én hver gang notifikationen udløses.

```toml
# Type: string or array of strings
# Values: `"<string>"`, `["<string>", "<string>"]` see above for built-in sounds, eg: "zone" or external sound.
# Default: not set

[notifications.<notification>]
sound = ["zone", "peck"]
```

## `show_toast`

Notifikationen skal udløse en toast i operativsystemet.

```toml
# Type: boolean
# Values: true, false
# Default: false

[notifications.<notification>]
show_toast = true
```

## `request_attention`

Notifikationen skal bede om brugerens opmærksomhed til sit vindue (også kaldet urgency). Den præcise
adfærd afhænger af platformen:

- macOS: Dock-ikonet hopper én gang.
- Windows: Blinker med proceslinjeknappen, indtil programmet har fokus.
- Linux: Afhænger af skrivebordsmiljøet.

```toml
# Type: boolean
# Values: true, false
# Default: false

[notifications.<notification>]
request_attention = true
```

## `show_content`

Notifikationen skal vise indholdet af udløseren (som beskrevet i [tabellen ovenfor](#typer)).

```toml
# Type: boolean
# Values: true, false
# Default: false

[notifications.<notification>]
show_content = true
```

## `delay`

Forsinkelse i millisekunder, før næste notifikation udløses.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 500

[notifications.<notification>]
delay = 250
```

## `exclude`

[Eksklusionsbetingelser](da-Inclusion-Exclusion-Conditions), hvor du ikke får
notifikationer. Inklusionsbetingelser har forrang over eksklusionsbetingelser.
Du kan også udelukke alle betingelser ved at sætte den til `"all"` eller `"*"`.

Kun tilgængelig for notifikationerne `channel`, `direct_message`, `file_transfer_request` og
`highlight`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[notifications.<direct_message|file_transfer_request>]
exclude = { users = ["WoggleUser1"] }

[notifications.highlight]
exclude = { users = ["WoggleUser1", "#woggle"] }
```

## `include`

[Inklusionsbetingelser](da-Inclusion-Exclusion-Conditions), hvor du får
notifikationer. Notifikationer er aktiveret under alle betingelser, medmindre de udtrykkeligt er
udelukket, så denne indstilling er kun relevant i kombination med indstillingen
`exclude`.

Kun tilgængelig for notifikationerne `channel`, `direct_message`, `file_transfer_request` og
`highlight`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[notifications.<direct_message|file_transfer_request>]
include = { users = ["WoggleUser1"] }

[notifications.highlight]
include = { users = ["WoggleUser1", "#woggle"] }
```
