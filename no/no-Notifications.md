<!-- markdownlint-disable MD033 -->

# Varsler

*Oversatt fra [engelsk](no-Notifications). Rediger gjerne på GitHub.*

Tilpass og slå på varsler.

```toml
[notifications]
direct_message = { sound = "peck", show_toast = true }

[notifications.highlight]
sound = "dong"
exclude = { users = ["NickServ"], channels = ["#woggle"] }
```

## Typer

Disse varslene er tilgjengelige:

| Navn                    | Beskrivelse                                          | Innhold      |
| ----------------------- | ---------------------------------------------------- | ------------ |
| `channel`               | Utløses når en melding mottas i en kanal             | Meldingstekst |
| `connected`             | Utløses når en server kobles til                     | Ingen        |
| `direct_message`        | Utløses når en direktemelding mottas                 | Meldingstekst |
| `disconnected`          | Utløses når en server kobles fra                     | Ingen        |
| `file_transfer_request` | Utløses når en forespørsel om filoverføring mottas   | Filnavn      |
| `highlight`             | Utløses når du blir uthevet i en buffer eller får svar | Meldingstekst |
| `monitored_online`      | Utløses når en bruker du overvåker kommer på nett    | Ingen        |
| `monitored_offline`     | Utløses når en bruker du overvåker går av nett       | Ingen        |
| `reconnected`           | Utløses når en server kobler til igjen               | Ingen        |
| `reaction`              | Utløses når en annen bruker reagerer på meldingen din | Meldingstekst |

> [!NOTE]
>
> `channel` er en liste med tabeller, der hver oppføring er et varsel for én
> kanal. Følgende viser for eksempel et toast-varsel for hver
> melding i `#woggle`:
>
> ```toml
> [notifications.channel."#woggle"]
> show_toast = true
> # these two options will restrict the notifications to a server named "Libera"
> exclude = "*"
> include = { servers = ["Libera"] }
> ```
>

## Innebygde lyder

Tabellen under viser alle tilgjengelige innebygde lyder

| Lydnavn    | Forhåndslytt                                                                  |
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

Varsellyd. Støtter både innebygde lyder og eksterne lydfiler
(`mp3`, `ogg`, `flac` eller `wav` lagt i mappen `sounds` i
[konfigurasjonsmappen](no-Configuration#mappe)).

Når flere lyder er angitt, velger Woggle en tilfeldig hver gang varselet utløses.

```toml
# Type: string or array of strings
# Values: `"<string>"`, `["<string>", "<string>"]` see above for built-in sounds, eg: "zone" or external sound.
# Default: not set

[notifications.<notification>]
sound = ["zone", "peck"]
```

## `show_toast`

Varselet skal utløse et toast-varsel i operativsystemet.

```toml
# Type: boolean
# Values: true, false
# Default: false

[notifications.<notification>]
show_toast = true
```

## `request_attention`

Varselet skal be om brukerens oppmerksomhet for vinduet sitt (også kalt urgency). Nøyaktig
oppførsel avhenger av plattformen:

- macOS: Får dock-ikonet til å sprette én gang.
- Windows: Blinker oppgavelinjeknappen til programmet har fokus.
- Linux: Avhenger av skrivebordsmiljøet.

```toml
# Type: boolean
# Values: true, false
# Default: false

[notifications.<notification>]
request_attention = true
```

## `show_content`

Varselet skal vise innholdet i det som utløste det (som beskrevet i [tabellen over](#typer)).

```toml
# Type: boolean
# Values: true, false
# Default: false

[notifications.<notification>]
show_content = true
```

## `delay`

Ventetid i millisekunder før neste varsel utløses.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 500

[notifications.<notification>]
delay = 250
```

## `exclude`

[Ekskluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der du ikke skal
varsles. Inkluderingsbetingelser har forrang over ekskluderingsbetingelser.
Du kan også ekskludere alle betingelser ved å sette verdien til `"all"` eller `"*"`.

Bare tilgjengelig for varslene `channel`, `direct_message`, `file_transfer_request` og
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

[Inkluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der du skal
varsles. Varsler er slått på under alle betingelser med mindre de er eksplisitt
ekskludert, så denne innstillingen er bare relevant sammen med innstillingen
`exclude`.

Bare tilgjengelig for varslene `channel`, `direct_message`, `file_transfer_request` og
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
