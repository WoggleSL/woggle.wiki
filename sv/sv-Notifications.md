<!-- markdownlint-disable MD033 -->

# Notiser

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Notifications)

Anpassa och aktivera notiser.

```toml
[notifications]
direct_message = { sound = "peck", show_toast = true }

[notifications.highlight]
sound = "dong"
exclude = { users = ["NickServ"], channels = ["#woggle"] }
```

## Typer

Följande notiser finns:

| Namn                    | Beskrivning                                          | Innehåll     |
| ----------------------- | ---------------------------------------------------- | ------------ |
| `channel`               | Utlöses när ett meddelande tas emot i en kanal       | Meddelandetext |
| `connected`             | Utlöses när en server ansluts                        | Saknas       |
| `direct_message`        | Utlöses när ett direktmeddelande tas emot            | Meddelandetext |
| `disconnected`          | Utlöses när en server kopplas från                   | Saknas       |
| `file_transfer_request` | Utlöses när en förfrågan om filöverföring tas emot   | Filnamn      |
| `highlight`             | Utlöses när du highlightas i en buffert eller får svar | Meddelandetext |
| `monitored_online`      | Utlöses när en användare du bevakar är online        | Saknas       |
| `monitored_offline`     | Utlöses när en användare du bevakar är offline       | Saknas       |
| `reconnected`           | Utlöses när en server ansluter igen                  | Saknas       |
| `reaction`              | Utlöses när en annan användare reagerar på ditt meddelande | Meddelandetext |

> [!NOTE]
>
> `channel` är en lista med tabeller, där varje post är en notis för en enskild
> kanal. Till exempel visar följande en toast-notis för varje
> meddelande i `#woggle`:
>
> ```toml
> [notifications.channel."#woggle"]
> show_toast = true
> # these two options will restrict the notifications to a server named "Libera"
> exclude = "*"
> include = { servers = ["Libera"] }
> ```
>

## Inbyggda ljud

Tabellen visar alla tillgängliga inbyggda ljud

| Ljudnamn   | Förhandslyssning                                                              |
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

Notisljud. Stöder både inbyggda ljud och externa ljudfiler
(`mp3`, `ogg`, `flac` eller `wav` som läggs i mappen `sounds` i
[konfigurationsmappen](sv-Configuration#mapp)).

När flera ljud anges väljer Woggle ett slumpmässigt varje gång notisen utlöses.

```toml
# Type: string or array of strings
# Values: `"<string>"`, `["<string>", "<string>"]` see above for built-in sounds, eg: "zone" or external sound.
# Default: not set

[notifications.<notification>]
sound = ["zone", "peck"]
```

## `show_toast`

Notisen ska utlösa en toast-notis i operativsystemet.

```toml
# Type: boolean
# Values: true, false
# Default: false

[notifications.<notification>]
show_toast = true
```

## `request_attention`

Notisen ska be om användarens uppmärksamhet för sitt fönster (alltså brådska, urgency). Exakt
beteende beror på plattformen:

- macOS: Dockikonen studsar en gång.
- Windows: Knappen i aktivitetsfältet blinkar tills programmet har fokus.
- Linux: Beror på skrivbordsmiljön.

```toml
# Type: boolean
# Values: true, false
# Default: false

[notifications.<notification>]
request_attention = true
```

## `show_content`

Notisen ska visa innehållet i det som utlöste den (enligt [tabellen ovan](#typer)).

```toml
# Type: boolean
# Values: true, false
# Default: false

[notifications.<notification>]
show_content = true
```

## `delay`

Fördröjning i millisekunder innan nästa notis utlöses.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 500

[notifications.<notification>]
delay = 250
```

## `exclude`

[Uteslutningsvillkor](sv-Inclusion-Exclusion-Conditions) där du inte ska
få notiser. Inkluderingsvillkor går före uteslutningsvillkor.
Du kan också utesluta alla villkor genom att sätta värdet till `"all"` eller `"*"`.

Finns bara för notiserna `channel`, `direct_message`, `file_transfer_request` och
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

[Inkluderingsvillkor](sv-Inclusion-Exclusion-Conditions) där du ska
få notiser. Notiser är på i alla villkor om de inte uttryckligen
utesluts, så den här inställningen spelar bara roll tillsammans med
inställningen `exclude`.

Finns bara för notiserna `channel`, `direct_message`, `file_transfer_request` och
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
