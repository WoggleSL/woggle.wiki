# Servere

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Servers)

Du kan definere flere serverafsnit i konfigurationsfilen. Hvert serverafsnit skal have et unikt navn, som bruges som identifikator i formatet `[servers.<name>]`.

Eksempler findes i følgende guider:

- [Eksempler på serverkonfigurationer](da-Example-Server-Configurations)
- [Flere servere](da-Multiple-Servers)
- [Forbind med soju](da-Connect-with-soju)
- [Forbind med ZNC](da-Connect-with-ZNC)

## Forbindelse

Indstillinger, der styrer, hvordan forbindelsen oprettes og vedligeholdes.

### `server`

Serveren, der skal forbindes til. Må ikke indeholde protokol, port, brugernavn eller adgangskode (dvs. det skal se ud som `"irc.libera.chat"` og ikke `"ircs://irc.libera.chat:6697"`).

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
server = "irc.libera.chat"
```

### `port`

Porten, der skal forbindes på. Hvis du vil bruge en klartekstport som 6667, SKAL du også ændre indstillingen `use_tls`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: based on connection parameters, see table

[servers.<name>]
port = 6697
```

> [!NOTE]
> Hvis du lader `port` være usat, vælges standardporte ud fra værdierne af `use_tls` og
> `use_websocket`:
>
> | `use_tls` | `use_websocket` | `port` |
> | --------- | --------------- | ------ |
> | `true`    | `false`         | `6697` |
> | `false`   | `false`         | `6667` |
> | `true`    | `true`          | `443`  |
> | `false`   | `true`          | `80`   |
>

### `use_tls`

Om TLS skal bruges. Woggle bruger de sikre protokol- og cipher suite-standarder,
som rustls leverer. Se
[TLS-kompatibilitet og fejlsøgning](da-TLS-Troubleshooting) for detaljer og kommandoer,
der kan bruges til at teste en server.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
use_tls = true
```

### `dangerously_accept_invalid_certs`

Når den er `true`, springes al certifikatvalidering over. Det aktiverer ikke
ikke-understøttede protokolversioner, cipher suites, signaturalgoritmer eller
nøgleudvekslingsmetoder. Se
[TLS-kompatibilitet og fejlsøgning](da-TLS-Troubleshooting) for mere information.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>]
dangerously_accept_invalid_certs = false
```

### `root_cert_path`

Stien til serverens TLS-rodcertifikat i PEM-format.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
root_cert_path = ""
```

### `use_websocket`

Om forbindelsen skal bruge IRCv3 WebSocket-transport. Når den er aktiveret, forbinder Woggle til `ws://`, hvis [`use_tls`](#use_tls) er `false`, og `wss://`, hvis [`use_tls`](#use_tls) er `true`.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>]
use_websocket = false
```

### `websocket_path`

WebSocket-anmodningens sti. For soju HTTPS-lyttere eller reverse proxies er det som regel `"/socket"`.

```toml
# Type: string
# Values: any path
# Default: "/"

[servers.<name>]
websocket_path = "/"
```

### `websocket_ping_time`

Intervallet i sekunder mellem WebSocket-pings, når [`use_websocket`](#use_websocket) er `true`. Pings sendes periodisk uanset IRC-trafik, ud over de almindelige IRC-pings, som styres af [`ping_time`](#ping_time).

```toml
# Type: integer
# Values: any positive integer
# Default: 60

[servers.<name>]
websocket_ping_time = 60
```

### `proxy`

Egen proxy til den angivne server

Logikken er følgende:

- Hvis der er angivet en serverproxy, bruges den.
- Hvis der ikke er angivet en serverproxy, bruges den globale proxy.
- Hvis den globale proxy ikke er angivet, bruges en almindelig forbindelse.

Konfigurationssyntaksen og de understøttede proxytyper svarer til den globale [Proxy](da-Proxy), men er knyttet til den aktuelle `servers.<name>`:

```toml
[servers.<name>.proxy.http]
host = "192.168.1.100"
port = 1080
username = "username"
password_keyring = true
```

eller

```toml
[servers.<name>.proxy.socks5]
host = "192.168.1.100"
port = 1080
username = "username"
password_keyring = true
```

Med `password_keyring = true` bruger Woggle `servers.<name>.proxy.http.password` eller `servers.<name>.proxy.socks5.password`. Se [guiden til systemets nøglering](da-Storing-Passwords-in-the-System-Keyring).

### `autoconnect`

Om der skal forbindes til serveren, når Woggle startes, eller når forbindelsesoplysningerne i serverkonfigurationen ændres.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
autoconnect = true
```

### `reconnect_delay`

Tiden i sekunder, før der forsøges at genoprette forbindelsen til serveren, når forbindelsen er afbrudt.

```toml
# Type: integer
# Values: any positive integer
# Default: 10

[servers.<name>]
reconnect_delay = 10
```

### `max_connection_attempts`

Maksimalt antal forbindelsesforsøg, før autoconnect slås fra, eller `"unlimited"` for ubegrænsede forsøg.  Forbindelsesforsøg kan genstartes manuelt fra kontekstmenuen (højreklikmenuen) på serverbufferen.

```toml
# Type: integer
# Values: any positive integer or "unlimited"
# Default: 10

[servers.<name>]
max_connection_attempts = 10
```

### `ping_time`

Tiden i sekunder uden aktivitet, før klienten pinger serveren.

```toml
# Type: integer
# Values: any positive integer
# Default: 180

[servers.<name>]
ping_time = 180
```

### `ping_timeout`

Tiden i sekunder, der ventes på et ping-svar, før der forsøges at genoprette forbindelsen.

```toml
# Type: integer
# Values: any positive integer
# Default: 20

[servers.<name>]
ping_timeout = 20
```

### `anti_flood`

Parametre, der styrer, hvor hurtigt beskeder sendes til servere uden [SAFERATE](https://github.com/ircv3/ircv3-specifications/pull/556).

#### `rate`

Tiden (i millisekunder) mellem afsendelse af beskeder til servere uden SAFERATE. Timingen er ikke strengt garanteret; små grupper af beskeder kan få lov at blive sendt hurtigere, beskeder kan blive forsinket for at blive samlet i batches, automatiske beskeder indgår i køen (de fleste med lavere prioritet end brugerbeskeder) osv.

```toml
# Type: integer
# Values: 100 .. 60000
# Default: 2000

[servers.<name>]
anti_flood.rate = 2000
```

#### `burst`

Det største antal beskeder, der må sendes i et burst til servere uden SAFERATE.  Hastigheden, hvormed bursts kan sendes, styres af [`anti_flood.rate`](#rate).

```toml
# Type: integer
# Values: 1 .. 32
# Default: 6

[servers.<name>]
anti_flood.burst = 2
```

## Bruger

### `nickname`

Klientens nick.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
nickname = ""
```

### `alt_nicks`

Alternative nicks til klienten, hvis standardnicket er optaget.

```toml
# Type: array of strings
# Values: array of any strings
# Default: not set

[servers.<name>]
alt_nicks = ["Foo", "Bar"]
```

### `realname`

Klientens rigtige navn.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
realname = ""
```

### `metadata`

Sæt værdier for metadatanøgler (`"display-name"`, `"avatar"`, `"pronouns"`, `"homepage"`, `"color"` eller `"status"`).

```toml
# Type: map
# Values: metadata key & string value key-value pairs
# Default: not set

[servers.<name>]
metadata = { pronouns = "they/them" }
```

| **Nøgle**      | **Brug i Woggle**         | **Værdiformat**  | **Eksempelværdi** |
| -------------- | ------------------------- | ---------------- | ----------------- |
| `avatar`       | Avatar, der vises i brugerens kontekstmenu | URL til et billede, med en valgfri {size}-substitution, der angiver størrelsen i pixels, der skal indlæses | `https://example.com/avatar/{size}/asdf.jpg` |
| `color`        | Farve, der bruges til at style nicket ([`display.adapt_metadata_colors`](da-Display#adapt_metadata_colors)), og som vises i brugerens kontekstmenu | HTML-stil med 6 hexadecimale cifre | `#800040` |
| `display-name` | Navn, der kan vises som brugerens primære identifikator ([`display.nickname`](da-Display#nickname) & [`display.nicklist_nickname`](da-Display#nicklist_nickname)), og som vises i brugerens kontekstmenu | Vilkårlig streng | Cio Cioelle Estrella Von Maximus the Third |
| `homepage`     | Vises som et klikbart link i brugerens kontekstmenu | Vilkårlig URL | `https:://personal-site.meow/` |
| `pronouns`     | Pronomener, der kan vises ved brugerens navn ([`display.nickname`](da-Display#nickname) & [`display.nicklist_nickname`](da-Display#nicklist_nickname)), og som vises i brugerens kontekstmenu | Vilkårlig streng | `she/her (妳/她)` |
| `status`       | Vises i brugerens kontekstmenu | Vilkårlig streng | `awaiting a new life in the off-world colonies` |

Flere detaljer findes i IRCv3-registret over [brugermetadata](https://ircv3.net/registry.html#user-metadata).

> [!NOTE]
> Se [`metadata`](da-Metadata) for at konfigurere abonnementer på metadatanøgler.

### `umodes`

Brugertilstandsstreng (modestring), der sættes ved forbindelse.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
umodes = "+RB-x"
```

## Godkendelse

Indstillinger, der styrer, hvordan Woggle godkendes over for serveren.

<a name="sasl-plain"></a>
### `sasl.plain`

Almindelig SASL-godkendelse med brugernavn og adgangskode. Se [guiden fra Libera.Chat](https://libera.chat/guides/sasl) for mere information.

#### `username`

Kontonavnet, der bruges til godkendelse.  Hvis det ikke er sat, bruges det konfigurerede [`nickname`](#nickname).

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
username = "username"
```

#### `password`

Adgangskoden til den konto, der bruges til godkendelse.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
password = "password"
```

#### `password_keyring`

Læs `password` fra [systemets nøglering](da-Storing-Passwords-in-the-System-Keyring). Sæt den til `true` for at bruge `servers.<name>.sasl.plain.password`. Angiv en streng for at bruge et eget postnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>.sasl.plain]
password_keyring = true
```

#### `password_file`

Læs `password` fra filen på den angivne sti.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
password_file = "/path/to/password-file"
```

#### `password_file_first_line_only`

Læs kun `password` fra den første linje i `password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.sasl.plain]
password_file_first_line_only = true
```

#### `password_command`

Udfører kommandoen med `sh` (eller tilsvarende) og læser `password` fra outputtet.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
password_command = ""
```

#### `disconnect_on_failure`

Afbryd forbindelsen til serveren, hvis SASL-godkendelsen mislykkes. Det er nyttigt på servere, der anvender en hostname cloak efter identifikation, såsom Libera.Chat. Uden denne indstilling ville en mislykket SASL-godkendelse medføre, at du forbinder med din rigtige IP/dit rigtige værtsnavn eksponeret.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.sasl.plain]
disconnect_on_failure = false
```

<a name="sasl-external"></a>
### `sasl.external`

Ekstern SASL-godkendelse bruger et PEM-kodet X509-certifikat.

Se [guiden fra Libera.Chat](https://libera.chat/guides/certfp) for mere information.

På nogle netværk kan `sasl.external` være betegnet som [SSL + CertFP](https://www.oftc.net/NickServ/CertFP/#automatically-identifying-using-ssl--certfp).

> [!TIP]
> Har du problemer med at registrere et nyt certifikat? Se [`disconnect_on_failure`](#disconnect_on_failure).

#### `cert`

Stien til brugercertifikatet (PEM-kodet X509) til ekstern godkendelse.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.external]
cert = "/path/to/your/certificate.pem"
```

#### `key`

Stien til den private nøgle (PEM-kodet PKCS#8) til ekstern godkendelse (valgfri).[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.external]
key = "/path/to/your/private_key.pem"
```

#### `disconnect_on_failure`

Afbryd forbindelsen til serveren, hvis SASL-godkendelsen mislykkes. Det er nyttigt på servere, der anvender en hostname cloak efter identifikation, såsom Libera.Chat.

> [!WARNING]
> Når denne indstilling er sat til `false`, kan en mislykket SASL-godkendelse medføre, at du forbinder med din rigtige IP/dit rigtige værtsnavn eksponeret.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.sasl.external]
disconnect_on_failure = false
```

> [!TIP]
> Hvis du oplever øjeblikkelige afbrydelser, når du bruger et uregistreret certifikatfingeraftryk, skal du sætte `disconnect_on_failure` til `false`, før du fortsætter med registreringen af fingeraftrykket.
>
> Medmindre det er nødvendigt, så sæt `disconnect_on_failure` tilbage til `true` bagefter.

### `nick_password`

Klientens NICKSERV-adgangskode. Når det er muligt, anbefales det at bruge [`sasl.plain`](#sasl-plain) eller [`sasl.external`](#sasl-external) i stedet for NICKSERV.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
nick_password = ""
```

### `nick_password_keyring`

Læs `nick_password` fra [systemets nøglering](da-Storing-Passwords-in-the-System-Keyring). Sæt den til `true` for at bruge `servers.<name>.nick_password`. Angiv en streng for at bruge et eget postnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>]
nick_password_keyring = true
```

### `nick_password_file`

Læs `nick_password` fra filen på den angivne sti.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
nick_password_file = "/path/to/nick-password-file"
```

### `nick_password_file_first_line_only`

Læs kun `nick_password` fra den første linje i `nick_password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
nick_password_file_first_line_only = true
```

### `nick_password_command`

Udfører kommandoen med `sh` (eller tilsvarende) og læser `nick_password` fra outputtet.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
nick_password_command = ""
```

### `nick_identify_syntax`

Serverens NICKSERV IDENTIFY-syntaks.

```toml
# Type: string
# Values: "nick-password", "password-nick"
# Default: not set

[servers.<name>]
nick_identify_syntax = ""
```

### `should_ghost`

Om klienten skal bruge NickServ GHOST til at genvinde sit primære nick, hvis det er i brug.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>]
should_ghost = false
```

### `ghost_sequence`

Kommandoen/kommandoerne, der skal sendes til NickServ for at genvinde et nick.

```toml
# Type: array of strings
# Values: array of any strings
# Default: ["REGAIN"]

[servers.<name>]
ghost_sequence = ["REGAIN"]
```

### `username`

Klientens brugernavn.  Hvis det ikke er sat, bruges det konfigurerede [`nickname`](#nickname).

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
username = ""
```

### `password`

Adgangskoden til at forbinde til serveren.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
password = ""
```

### `password_keyring`

Læs `password` fra [systemets nøglering](da-Storing-Passwords-in-the-System-Keyring). Sæt den til `true` for at bruge `servers.<name>.password`. Angiv en streng for at bruge et eget postnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>]
password_keyring = true
```

### `password_file`

Læs adgangskoden fra filen på den angivne sti.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
password_file = "/path/to/password-file"
```

### `password_file_first_line_only`

Læs kun `password` fra den første linje i `password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
password_file_first_line_only = true
```

### `password_command`

Udfører kommandoen med `sh` (eller tilsvarende) og læser `password` fra outputtet.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
password_command = ""
```

> [!TIP]
> Flatpak-brugere skal give adgang til værtskommandoer.
>
> Kør følgende i terminalen:
>
> ```sh
> flatpak override io.github.WoggleSL.Woggle --talk-name=org.freedesktop.Flatpak
> ```
>
> Sæt derefter `password_command` til `flatpak-spawn --host <password_command>`

## Ved forbindelse

Indstillinger, der styrer, hvordan tilstanden sættes, når der forbindes til serveren.

### `channels`

En liste af kanaler, der skal gås ind i ved forbindelse.  Kanaler kan dæmpes (vises kun i sidebaren, hvis de har en ulæst-/highlight-indikator) ved at angive dem som `{ name = "#channel", mute = true }`.

```toml
# Type: array of strings
# Values: array of any strings
# Default: not set

[servers.<name>]
channels = ["#foo", { name = "#bar", mute = true }]
```

### `channel_keys`

En tilknytning fra kanalnavne til nøgler (adgangskoder) til join-ved-forbindelse.

```toml
# Type: map
# Values: map with string key value
# Default: {}

[servers.<name>]
channel_keys = { "#foo" = "password" }
```

### `channel_keys_keyring`

Et map fra kanalnavne til poster i [systemets nøglering](da-Storing-Passwords-in-the-System-Keyring). Sæt en kanal til `true` for at bruge `servers.<name>.channel_keys.<channel>`. Angiv en streng for at bruge et eget postnavn.

```toml
# Type: map
# Values: map with string key and boolean or string value
# Default: {}

[servers.<name>]
channel_keys_keyring = { "#foo" = true }
```

### `order_channels_by`

Rækkefølgen for kanaler, der vises i sidebaren for den aktuelle server.

- `"name"`: Sortér kanaler kun efter navn og ignorér chantypes (kanalpræfikser, f.eks. `#` og `##`).
- `"name-and-prefix"`: Sortér kanaler efter navn inklusive deres chantypes.
- `"config"`: Sortér kanaler i den rækkefølge, de står i din servers `channels`-
  liste. Kanaler, der ikke er på listen, kommer til sidst og sorteres efter standarden (`"name"`).

Hvis den ikke er sat, hentes værdien fra sidebarkonfigurationen: [order_channels_by](da-Sidebar#order_channels_by).

```toml
# Type: string
# Values: "name", "name-and-prefix", "config"
# Default: "name"

[servers.<name>]
order_channels_by = "config"

# Example: When using "config", channels appear in this exact order:
channels = ["#rust", "#woggle", "#woggle-test"]
# Result: #rust → #woggle → #woggle-test → (any other channels are sorted by "name")
```

### `queries`

En liste af queries, der skal tilføjes til sidebaren ved forbindelse.  Queries kan dæmpes (vises kun i sidebaren, hvis de har en ulæst-/highlight-indikator) ved at angive dem som `{ name = "#channel", mute = true }`.

```toml
# Type: array of strings
# Values: array of any strings
# Default: not set

[servers.<name>]
queries = ["alice", { name = "bob", mute = true }]
```

### `on_connect`

Kommandoer, der udføres, når der er forbundet, i den rækkefølge, de er angivet. Kommandoen `/delay <seconds>` kan bruges til at indsætte en forsinkelse mellem kommandoer.

```toml
# Type: array of string
# Values: array of any strings
# Default: not set

[servers.<name>]
on_connect = ["/msg NickServ IDENTIFY foo bar", "/delay 2", "/join registered-club"]
```

## Funktioner

Indstillinger, der styrer, hvordan funktioner, som serveren og/eller Woggle leverer, bruges.

### `icon`

Indstillinger for servericoner.

#### `enabled`

Styr, om der bruges et eget servericon i sidebaren.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.icon]
enabled = true
```

<a name="override-url"></a>
#### `override_url`

Tilsidesæt den server-icon-URL, som serveren annoncerer via ISUPPORT.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.icon]
override_url = "https://libera.chat/static/img/libera-color.svg"
```

<a name="sidebar-visibility"></a>
### `sidebar_visibility`

Styr serverens oprindelige synlighed i sidebaren.

```toml
# Type: string
# Values: "expanded", "collapsed"
# Default: "expanded"

[servers.<name>]
sidebar_visibility = "collapsed"
```

### `filters`

Filtrér beskeder ud fra forskellige kriterier.

#### `ignore`

En liste af brugere, der skal ignoreres. Brugere kan identificeres på en af disse fire måder:

- En streng med det præcise nick, der skal ignoreres i alle sammenhænge (tilsvarende nicks, som defineret af serverens [casemapping](https://modern.ircdocs.horse/#casemapping-parameter), ignoreres).
- Et par af bruger og kanal, skrevet som `{ user = "nickname", channel = "#channel" }`, for kun at ignorere brugeren i den angivne kanal.
- Et regulært udtryk, skrevet som `{ regex = "pattern" }`, hvor alle brugere, hvis nick matcher det regulære udtryk, ignoreres.
- Et par af regulært udtryk og kanal, skrevet som `{ regex = "pattern", channel = "#channel" }`, hvor alle brugere, hvis nick matcher det regulære udtryk, ignoreres i den angivne kanal.

```toml
# Type: array of user identifiers
# Values: array of any user identifiers
# Default: not set

[servers.<name>.filters]
ignore = [
"ignored_user",
{ regex = '''(?i)ignored_users-.*''' },
{ user = "user_in_channel", channel = "#channel_with_user" },
{ regex = '''(?i)users_in_channel-.*''', channel = "#channel_with_users" }
]
```

#### `regex`

En liste af regex, der bruges til at filtrere beskeder; hvis der findes et match i beskedteksten, skjules beskeden.

```toml
# Type: array of strings
# Values: array of any strings
# Default: not set

[servers.<name>.filters]
regex = [
'''(?i)\bunwanted_pattern\b''',
'''^[A-Z ]+$''',
]
```

### `reroute`

Omdirigerer private `PRIVMSG`-/`NOTICE`-beskeder fra brugere til en anden buffer i stedet for en query-buffer.

Hver post understøtter:

- `user` - den afsender/modtager af private beskeder, der skal matches; "\*" angiver alle brugere
- `target` - destinationsbuffer for matchende private beskeder:
  - `{ channel = "#name" }` dirigerer til en kanalbuffer
  - `"server"` dirigerer til serverbufferen
- `follow` - når `true`, dirigeres til den aktuelt fokuserede kanal- eller serverbuffer
  på samme server. Falder tilbage til `target`, når ingen buffer
  er fokuseret.

#### `query`

Omdirigér private `PRIVMSG`-beskeder fra bestemte brugere til en anden buffer i stedet for en query-buffer.

Dette ændrer kun, hvor Woggle viser beskederne. Beskederne er stadig private og er ikke synlige for andre brugere i kanalen.

```toml
# Type: array
# Default: []

[servers.<name>.reroute]
query = [
  { user = "Q", target = { channel = "#foo" }, follow = true },
  { user = "ChanServ", target = "server" },
]
```

#### `notice`

Omdirigér private `NOTICE`-beskeder fra bestemte brugere til en anden buffer i stedet for en query-buffer.

Dette ændrer kun, hvor Woggle viser notice-beskederne. Beskederne er stadig private og er ikke synlige for andre brugere i kanalen.

```toml
# Type: array
# Default: []

[servers.<name>.reroute]
notice = [
  { user = "MyBot", target = { channel = "#my-channel" } },
  { user = "*", target = "server" },
]
```

### `automated_chathistory`

Om automatiske anmodninger om [IRCv3 Chat History](https://ircv3.net/specs/extensions/chathistory) skal være aktiveret (hvis serveren understøtter det).  For eksempel automatisk at anmode om historik, når du går ind i en kanal, siden den sidst modtagne besked i kanalen.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
automated_chathistory = true
```

### `filehost`

Se [guiden til filhost](da-File-Uploads) for brugsoplysninger. For globale uploadindstillinger se [Filupload](da-File-Upload).

#### `enabled`

Aktivér eller deaktivér filhost-understøttelse for denne server.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.filehost]
enabled = true
```

<a name="override-url-1"></a>
#### `override_url`

Tilsidesæt den filhost-URL, som serveren annoncerer via ISUPPORT. Filhosten skal være kompatibel med specifikationen `soju.im/filehost`.

Ved forbindelse over TLS afvises almindelige `http://`-URL'er, medmindre værten er en loopback-adresse.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost]
override_url = "https://example.org/upload"
```

#### `credentials`

Angiv, hvilke loginoplysninger der skal bruges til filhost. Som standard bruges de SASL-loginoplysninger, der bruges til serveren, hvis de er angivet.

```toml
# Type: string or SASL
# Values: "server", "none", or SASL as described in credentials.plain or credentials.external
# Default: "server"

[servers.<name>.filehost]
credentials = "none"
```

##### `credentials.plain`

Almindelig SASL-godkendelse med brugernavn og adgangskode, til brug for filhost i stedet for servergodkendelse.

###### `username`

Kontonavnet, der bruges til godkendelse.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
username = "username"
```

###### `password`

Adgangskoden til den konto, der bruges til godkendelse.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
password = "password"
```

###### `password_keyring`

Læs `password` fra [systemets nøglering](da-Storing-Passwords-in-the-System-Keyring). Sæt den til `true` for at bruge `servers.<name>.filehost.credentials.plain.password`. Angiv en streng for at bruge et eget postnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>.filehost.credentials.plain]
password_keyring = true
```

###### `password_file`

Læs `password` fra filen på den angivne sti.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
password_file = "/path/to/password-file"
```

###### `password_file_first_line_only`

Læs kun `password` fra den første linje i `password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.filehost.credentials.plain]
password_file_first_line_only = true
```

###### `password_command`

Udfører kommandoen med `sh` (eller tilsvarende) og læser `password` fra outputtet.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
password_command = ""
```

##### `credentials.external`

Ekstern SASL-godkendelse bruger et PEM-kodet X509-certifikat, til brug for filhost i stedet for servergodkendelse. [Reference](https://libera.chat/guides/certfp).

###### `cert`

Stien til brugercertifikatet (PEM-kodet X509) til ekstern godkendelse.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.external]
cert = "/path/to/your/certificate.pem"
```

###### `key`

Stien til den private nøgle (PEM-kodet PKCS#8) til ekstern godkendelse (valgfri).[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.external]
key = "/path/to/your/private_key.pem"
```

### `typing`

Skriveindstillinger for kanal- og query-buffere på serveren.

#### `share`

Styr, om Woggle deler din skrivestatus med andre brugere på serveren.

```toml
# Type: boolean
# Values: true, false
# Default: `buffer.typing.share` is used if no value is provided for the server

[servers.<name>.typing]
share = false
```

#### `show`

Styr, om Woggle viser skrivestatus fra andre brugere på serveren.

```toml
# Type: boolean
# Values: true, false
# Default: `buffer.typing.show` is used if no value is provided for the server

[servers.<name>.typing]
show = true
```

### `monitor`

En liste af nicks, der skal [overvåges](https://ircv3.net/specs/extensions/monitor) (hvis IRCv3 Monitor understøttes af serveren).

> [!NOTE]
> Læs mere om [overvågning af brugere](da-Monitor-Users).

```toml
# Type: array of string
# Values: array of any strings
# Default: not set

[servers.<name>]
monitor = ["Foo", "Bar"]
```

### `confirm_message_delivery`

Om og hvor levering af sendte beskeder skal bekræftes, hvis serveren understøtter [`echo-message`](https://ircv3.net/specs/extensions/echo-message)

#### `enabled`

Styr, om levering af sendte beskeder skal bekræftes (hvis serveren understøtter [`echo-message`](https://ircv3.net/specs/extensions/echo-message)).

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.confirm_message_delivery]
enabled = true
```

#### `exclude`

[Eksklusionsbetingelser](da-Inclusion-Exclusion-Conditions), hvor bekræftelse af
levering af sendte beskeder springes over. Inklusionsbetingelser har forrang
over eksklusionsbetingelser. Du kan også udelukke alle betingelser ved at sætte den til
`"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: user & channel inclusion/exclusion conditions
# Default: not set

[servers.<name>.confirm_message_delivery]
exclude = "*"
```

#### `include`

[Inklusionsbetingelser](da-Inclusion-Exclusion-Conditions), hvor levering af sendte
beskeder bekræftes. Levering af sendte beskeder bekræftes under alle
betingelser (når den er aktiveret), medmindre de udtrykkeligt er udelukket, så denne indstilling er kun
relevant i kombination med indstillingen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: user & channel inclusion/exclusion conditions
# Default: not set

[servers.<name>.confirm_message_delivery]
include = { channels = ["#woggle"] }
```

### `who_poll_enabled`

Om WHO-polling er aktiveret (bruges til at give away-tilstand på servere, der ikke understøtter [away-notify](https://ircv3.net/specs/extensions/away-notify)).

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
who_poll_enabled = true
```

### `who_poll_interval`

WHO-pollinginterval (i sekunder) for servere uden [away-notify](https://ircv3.net/specs/extensions/away-notify). Specifikt tiden mellem de enkelte WHO-anmodninger. Øges automatisk, hvis serveren sender en besked om rate-begrænsning. Når serveren ikke understøtter SAFERATE (og [anti-flood-beskyttelse](#anti_flood) er aktiveret), øges `who_poll_interval` til mere end det dobbelte af [`anti_flood`](#anti_flood), hvis den ikke allerede er det.

```toml
# Type: integer
# Values: 1 .. 3600
# Default: 2

[servers.<name>]
who_poll_interval = 2
```

<a name="who-poll-in-flight-limit"></a>
### `who_poll_in_flight_limit`

Når `no-implicit-names` anmodes fra og bekræftes af serveren, styrer denne indstilling antallet af automatiske `WHO`-anmodninger, der sendes samtidigt.  Ellers ignoreres denne indstilling, og kun én automatisk `WHO`-anmodning er aktiv ad gangen.  Som standard anmodes `no-implicit-names` [ikke fra servere](#do-not-request).

```toml
# Type: integer
# Values: 1 .. 64
# Default: 8

[servers.<name>]
do_not_request = []
who_poll_in_flight_limit = 1
```

> [!WARNING]
> Hvis du bruger en værdi højere end `1` på nogle netværk (f.eks. Libera), kan det give en midlertidig udelukkelse, hvis du går ind i flere meget befolkede kanaler i en batch.

<a name="do-not-request"></a>
### `do_not_request`

[IRCv3-capabilities](https://ircv3.net/irc/), som **ikke** skal anmodes fra serveren.

Med undtagelse af `no-implicit-names` anmodes alle [understøttede IRCv3-capabilities](https://github.com/squidowl/halloy#ircv3-capabilities) (Woggle understøtter de samme som Halloy), der er tilgængelige, som standard.

```toml
# Type: array of strings
# Values: "account-notify", "away-notify", "batch", "bouncer-networks", "chathistory", "chghost", "echo-message", "event-playback", "extended-join", "extended-monitor", "invite-notify", "labeled-response", "message-tags", "message-redaction", "multiline", "multi-prefix", "metadata", "no-implicit-names", "read-marker", "sasl", "server-time", "setname", "userhost-in-names", "whoami"
# Default: ["no-implicit-names"]

[servers.<name>]
do_not_request = ["no-implicit-names", "labeled-response"]
```

> [!NOTE]
> For at anmode om `no-implicit-names` fra serveren skal du udelade den fra `do_not_request`.
>
> ```toml
> # Example: Requests `no-implicit-names` but not `labeled-response`.
> [servers.<name>]
> do_not_request = ["labeled-response"]
> ```

> [!WARNING]
> Når `no-implicit-names` aktiveres, skal kanalernes niklister udfyldes med `WHO`-anmodninger.  Nogle netværk kan også kræve lavere værdier for [`who_poll_in_flight_limit`](da-Servers#who-poll-in-flight-limit).

## `networks`

Brug `networks` til at ændre indstillinger for enkelte netværk på en bouncer.

```toml
# Type: map of network names to server settings
# Default: not set

[servers.home.networks.libera.filters]
ignore = ["Guest9702"]
```

Her er `home` det servernavn, der er givet til bouncen i Woggles konfigurationsfil,
og `libera` er netværksnavnet, som det er konfigureret på bouncen. Netværksnavne
skelner ikke mellem store og små bogstaver.

Netværket bruger indstillingerne fra `[servers.home]`, medmindre du tilsidesætter dem.

Du kan bruge `enabled = false` til at skjule et netværk og afbryde Woggles forbindelse til det
(det deaktiverer ikke netværket på bouncen). Hvis du sætter `enabled` tilbage til
`true`, forbinder Woggle til netværket igen.

Du kan også tilsidesætte:

- `automated_chathistory`
- `channels`
- `confirm_message_delivery`
- `do_not_request`
- `filters`
- `icon`
- `metadata`
- `monitor`
- `on_connect`
- `order_channels_by`
- `queries`
- `reroute`
- `sidebar_visibility`
- `typing`
- `umodes`
- `who_poll_enabled`

Se [Forbind med soju](da-Connect-with-soju#konfigurér-enkelte-netværk)
for et eksempel.

## `irc_protocol_log`

Logge over **alle** IRC-beskeder modtaget fra og sendt til serveren (loggede beskeder kan indeholde følsomme oplysninger og gemmes i klartekst).  Logfilerne findes her:

* Windows: `%AppData%\Roaming\woggle\irc_protocol_logs\<name>\`
* macOS: `~/Library/Application Support/woggle/irc_protocol_logs/<name>/` or `$HOME/.local/share/woggle/irc_protocol_logs/<name>/`
* Linux: `$XDG_DATA_HOME/woggle/irc_protocol_logs/<name>/`, `$HOME/.local/share/woggle/irc_protocol_logs/<name>/`, or `$HOME/.var/app/io.github.WoggleSL.Woggle/data/woggle/irc_protocol_logs/<name>/` (Flatpak)

> [!NOTE]
> Hvis serveren er forbundet via en bouncer, ligger serverens logmappe under bouncerens navn.

> [!WARNING]
> Ændring af indstillinger i dette afsnit udløser en afbrydelse og genforbindelse, hvis forbindelsen til serveren er aktiv.

### `enabled`

Styr, om IRC-beskeder logges.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>.irc_protocol_log]
enabled = true
```

### `format`

Format, der bruges til logning af IRC-beskeder.

| `format`       | **Sendte beskeder**                     | **Modtagne beskeder**                   |
| -------------- | --------------------------------------- | --------------------------------------- |
| `"goguma"`     | `{timestamp} RECEIVED -- {irc_message}` | `{timestamp}   SENT   -- {irc_message}` |
| `"halloy"`     | `{timestamp} <- {irc_message}`          | `{timestamp} -> {irc_message}`          |

```toml
# Type: string
# Values: "goguma", "halloy"
# Default: "halloy"

[servers.<name>.irc_protocol_log]
format = "goguma"
```

### `timestamp`

Tidszone, der bruges til Woggle-leverede tidsstempler i logfilerne og deres filnavne.  `"local"` bruger systemets lokale tidszone, og `"utc"` bruger UTC-tidszonen (kan være sværere at forstå, men er stabil, hvis systemet skifter tidszone).

```toml
# Type: string
# Values: "local", "utc"
# Default: "local"

[servers.<name>.irc_protocol_log]
timestamp = "utc"
```

[^1]: Windows-stier bør som regel angives som literal-strenge (f.eks. `'C:\Users\Default\'`), ellers skal mappeseparatorerne escapes (f.eks. `"C:\\Users\\Default\\"`).

[^2]: Relative stier får konfigurationsmappen som præfiks (dvs. hvis du har din config.toml i `/home/me/.config/woggle/config.toml`, bliver stien `.passwd/libera` omdannet til `/home/me/.config/woggle/.passwd/libera`).
