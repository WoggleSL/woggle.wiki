# Servere

*Oversatt fra [engelsk](no-Servers). Rediger gjerne på GitHub.*

Du kan definere flere serverseksjoner i konfigurasjonsfilen. Hver serverseksjon må ha et unikt navn, som brukes som identifikator i formatet `[servers.<name>]`.

Eksempler finner du i disse guidene:

- [Eksempler på serveroppsett](no-Example-Server-Configurations)
- [Flere servere](no-Multiple-Servers)
- [Koble til med soju](no-Connect-with-soju)
- [Koble til med ZNC](no-Connect-with-ZNC)

## Tilkobling

Innstillinger som styrer hvordan forbindelsen opprettes og holdes ved like.

### `server`

Serveren det skal kobles til. Skal ikke inneholde protokoll, port, brukernavn eller passord (altså: den skal se ut som `"irc.libera.chat"`, ikke `"ircs://irc.libera.chat:6697"`).

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
server = "irc.libera.chat"
```

### `port`

Porten det skal kobles til på. Hvis du vil bruke en klartekstport som 6667, MÅ du også endre innstillingen `use_tls`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: based on connection parameters, see table

[servers.<name>]
port = 6697
```

> [!NOTE]
> Hvis du ikke setter `port`, velges standardporter ut fra verdiene til `use_tls` og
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

Om TLS skal brukes. Woggle bruker de sikre protokoll- og chifferpakkestandardene
fra rustls. Se
[TLS-kompatibilitet og feilsøking](no-TLS-Troubleshooting) for detaljer og kommandoer
som kan brukes til å teste en server.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
use_tls = true
```

### `dangerously_accept_invalid_certs`

Når `true`, hoppes all sertifikatvalidering over. Dette slår ikke på
protokollversjoner, chifferpakker, signaturalgoritmer eller nøkkelutvekslingsmetoder
som ikke støttes. Se
[TLS-kompatibilitet og feilsøking](no-TLS-Troubleshooting) for mer informasjon.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>]
dangerously_accept_invalid_certs = false
```

### `root_cert_path`

Stien til rot-TLS-sertifikatet for denne serveren i PEM-format.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
root_cert_path = ""
```

### `use_websocket`

Om det skal kobles til med IRCv3 WebSocket-transport. Når dette er på, kobler Woggle til `ws://` hvis [`use_tls`](#use_tls) er `false`, og `wss://` hvis [`use_tls`](#use_tls) er `true`.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>]
use_websocket = false
```

### `websocket_path`

Forespørselsstien for WebSocket. For soju HTTPS-lyttere eller reverse proxyer er den vanligvis `"/socket"`.

```toml
# Type: string
# Values: any path
# Default: "/"

[servers.<name>]
websocket_path = "/"
```

### `websocket_ping_time`

Intervallet i sekunder mellom WebSocket-pinger når [`use_websocket`](#use_websocket) er `true`. Pinger sendes jevnlig, uavhengig av IRC-trafikk, i tillegg til de vanlige IRC-pingene som styres av [`ping_time`](#ping_time).

```toml
# Type: integer
# Values: any positive integer
# Default: 60

[servers.<name>]
websocket_ping_time = 60
```

### `proxy`

Egen proxy for den angitte serveren

Logikken er slik:

- Hvis en serverproxy er angitt, brukes den.
- Hvis ingen serverproxy er angitt, brukes den globale proxyen.
- Hvis den globale proxyen heller ikke er angitt, brukes en vanlig forbindelse uten proxy.

Syntaksen og de støttede proxytypene er lik den globale [Proxy](no-Proxy)-innstillingen, men knyttet til den aktuelle `servers.<name>`:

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

Med `password_keyring = true` bruker Woggle `servers.<name>.proxy.http.password` eller `servers.<name>.proxy.socks5.password`. Se [guiden om systemets nøkkelring](no-Storing-Passwords-in-the-System-Keyring).

### `autoconnect`

Om det skal kobles til serveren når Woggle starter eller når tilkoblingsdetaljene i serveroppsettet endres.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
autoconnect = true
```

### `reconnect_delay`

Ventetiden i sekunder før det prøves å koble til serveren igjen etter frakobling.

```toml
# Type: integer
# Values: any positive integer
# Default: 10

[servers.<name>]
reconnect_delay = 10
```

### `max_connection_attempts`

Maksimalt antall tilkoblingsforsøk før autoconnect slås av, eller `"unlimited"` for ubegrenset antall forsøk. Tilkoblingsforsøk kan startes på nytt manuelt fra kontekstmenyen (høyreklikkmenyen) på serverbufferen.

```toml
# Type: integer
# Values: any positive integer or "unlimited"
# Default: 10

[servers.<name>]
max_connection_attempts = 10
```

### `ping_time`

Hvor mange sekunder uten aktivitet det går før klienten pinger serveren.

```toml
# Type: integer
# Values: any positive integer
# Default: 180

[servers.<name>]
ping_time = 180
```

### `ping_timeout`

Hvor mange sekunder det ventes på svar på en ping før det prøves å koble til på nytt.

```toml
# Type: integer
# Values: any positive integer
# Default: 20

[servers.<name>]
ping_timeout = 20
```

### `anti_flood`

Parametere som styrer hvor fort meldinger sendes til servere uten [SAFERATE](https://github.com/ircv3/ircv3-specifications/pull/556).

#### `rate`

Tiden (i millisekunder) mellom hver melding som sendes til servere uten SAFERATE. Tidspunktene er ikke strengt garantert. Små grupper av meldinger kan få lov til å sendes raskere, meldinger kan bli forsinket for å sendes i batcher, automatiske meldinger er med i køen (de fleste med lavere prioritet enn brukermeldinger), osv.

```toml
# Type: integer
# Values: 100 .. 60000
# Default: 2000

[servers.<name>]
anti_flood.rate = 2000
```

#### `burst`

Det største antallet meldinger som kan sendes i en byge (burst) til servere uten SAFERATE. Hvor ofte bygene kan sendes, styres av [`anti_flood.rate`](#rate).

```toml
# Type: integer
# Values: 1 .. 32
# Default: 6

[servers.<name>]
anti_flood.burst = 2
```

## Bruker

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

Alternative nicker for klienten, hvis standardnicken er opptatt.

```toml
# Type: array of strings
# Values: array of any strings
# Default: not set

[servers.<name>]
alt_nicks = ["Foo", "Bar"]
```

### `realname`

Klientens ekte navn (realname).

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
realname = ""
```

### `metadata`

Sett verdier for metadatanøkler (`"display-name"`, `"avatar"`, `"pronouns"`, `"homepage"`, `"color"` eller `"status"`).

```toml
# Type: map
# Values: metadata key & string value key-value pairs
# Default: not set

[servers.<name>]
metadata = { pronouns = "they/them" }
```

| **Nøkkel**     | **Bruk i Woggle**         | **Verdiformat**  | **Eksempelverdi** |
| -------------- | ------------------------- | ---------------- | ----------------- |
| `avatar`       | Avatar som vises i brukerens kontekstmeny | URL til et bilde, med en valgfri {size}-erstatning som angir størrelsen i piksler som skal lastes | `https://example.com/avatar/{size}/asdf.jpg` |
| `color`        | Farge som brukes til å style nicken ([`display.adapt_metadata_colors`](no-Display#adapt_metadata_colors)), og som vises i brukerens kontekstmeny | HTML-stil, 6 heksadesimale sifre | `#800040` |
| `display-name` | Navn som kan vises som hovedidentifikator for en bruker ([`display.nickname`](no-Display#nickname) og [`display.nicklist_nickname`](no-Display#nicklist_nickname)), og som vises i brukerens kontekstmeny | Hvilken som helst streng | Cio Cioelle Estrella Von Maximus the Third |
| `homepage`     | Vises som en klikkbar lenke i brukerens kontekstmeny | Hvilken som helst URL | `https:://personal-site.meow/` |
| `pronouns`     | Pronomen som kan vises ved siden av brukerens navn ([`display.nickname`](no-Display#nickname) og [`display.nicklist_nickname`](no-Display#nicklist_nickname)), og som vises i brukerens kontekstmeny | Hvilken som helst streng | `she/her (妳/她)` |
| `status`       | Vises i brukerens kontekstmeny | Hvilken som helst streng | `awaiting a new life in the off-world colonies` |

For flere detaljer, se IRCv3-registeret over [brukermetadata](https://ircv3.net/registry.html#user-metadata).

> [!NOTE]
> For å sette opp abonnement på metadatanøkler, se [`metadata`](no-Metadata).

### `umodes`

Brukermodestreng som settes ved tilkobling.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
umodes = "+RB-x"
```

## Autentisering

Innstillinger som styrer hvordan Woggle autentiserer seg mot serveren.

<a name="sasl-plain"></a>
### `sasl.plain`

SASL PLAIN-autentisering med brukernavn og passord. Se [guiden fra Libera.Chat](https://libera.chat/guides/sasl) for mer informasjon.

#### `username`

Kontonavnet som brukes til autentisering. Hvis det ikke er satt, brukes den oppsatte [`nickname`](#nickname).

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
username = "username"
```

#### `password`

Passordet som hører til kontoen som brukes til autentisering.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
password = "password"
```

#### `password_keyring`

Les `password` fra [systemets nøkkelring](no-Storing-Passwords-in-the-System-Keyring). Sett denne til `true` for å bruke `servers.<name>.sasl.plain.password`. Sett en streng for å bruke et eget oppføringsnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>.sasl.plain]
password_keyring = true
```

#### `password_file`

Les `password` fra filen på den angitte stien.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
password_file = "/path/to/password-file"
```

#### `password_file_first_line_only`

Les `password` bare fra den første linjen i `password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.sasl.plain]
password_file_first_line_only = true
```

#### `password_command`

Kjører kommandoen med `sh` (eller tilsvarende) og leser `password` fra utdataene.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
password_command = ""
```

#### `disconnect_on_failure`

Koble fra serveren hvis SASL-autentiseringen mislykkes. Dette er nyttig på servere som setter en vertsnavn-cloak etter at du har identifisert deg, som Libera.Chat. Uten dette valget ville en mislykket SASL-autentisering føre til at du kobler til med ekte IP/vertsnavn synlig.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.sasl.plain]
disconnect_on_failure = false
```

<a name="sasl-external"></a>
### `sasl.external`

SASL EXTERNAL-autentisering bruker et PEM-kodet X509-sertifikat.

Se [guiden fra Libera.Chat](https://libera.chat/guides/certfp) for mer informasjon.

På noen nettverk kan `sasl.external` hete [SSL + CertFP](https://www.oftc.net/NickServ/CertFP/#automatically-identifying-using-ssl--certfp).

> [!TIP]
> Har du problemer med å registrere et nytt sertifikat? Se [`disconnect_on_failure`](#disconnect_on_failure).

#### `cert`

Stien til det PEM-kodede X509-brukersertifikatet for EXTERNAL-autentisering.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.external]
cert = "/path/to/your/certificate.pem"
```

#### `key`

Stien til den PEM-kodede PKCS#8-privatnøkkelen for EXTERNAL-autentisering (valgfri).[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.external]
key = "/path/to/your/private_key.pem"
```

#### `disconnect_on_failure`

Koble fra serveren hvis SASL-autentiseringen mislykkes. Dette er nyttig på servere som setter en vertsnavn-cloak etter at du har identifisert deg, som Libera.Chat.

> [!WARNING]
> Når dette valget er satt til `false`, kan en mislykket SASL-autentisering føre til at du kobler til med ekte IP/vertsnavn synlig.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.sasl.external]
disconnect_on_failure = false
```

> [!TIP]
> Hvis du blir koblet fra med en gang når du bruker et uregistrert sertifikatfingeravtrykk, må du sette `disconnect_on_failure` til `false` før du går videre med registreringen av fingeravtrykket.
>
> Sett `disconnect_on_failure` tilbake til `true` etterpå, med mindre du trenger det.

### `nick_password`

Klientens NICKSERV-passord. Når det er mulig, anbefales det å bruke [`sasl.plain`](#sasl-plain) eller [`sasl.external`](#sasl-external) i stedet for NICKSERV.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
nick_password = ""
```

### `nick_password_keyring`

Les `nick_password` fra [systemets nøkkelring](no-Storing-Passwords-in-the-System-Keyring). Sett denne til `true` for å bruke `servers.<name>.nick_password`. Sett en streng for å bruke et eget oppføringsnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>]
nick_password_keyring = true
```

### `nick_password_file`

Les `nick_password` fra filen på den angitte stien.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
nick_password_file = "/path/to/nick-password-file"
```

### `nick_password_file_first_line_only`

Les `nick_password` bare fra den første linjen i `nick_password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
nick_password_file_first_line_only = true
```

### `nick_password_command`

Kjører kommandoen med `sh` (eller tilsvarende) og leser `nick_password` fra utdataene.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
nick_password_command = ""
```

### `nick_identify_syntax`

Syntaksen til serverens NICKSERV IDENTIFY.

```toml
# Type: string
# Values: "nick-password", "password-nick"
# Default: not set

[servers.<name>]
nick_identify_syntax = ""
```

### `should_ghost`

Om klienten skal bruke NickServ GHOST for å ta tilbake hovednicken sin hvis den er i bruk.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>]
should_ghost = false
```

### `ghost_sequence`

Kommandoen(e) som skal sendes til NickServ for å få tilbake en nick.

```toml
# Type: array of strings
# Values: array of any strings
# Default: ["REGAIN"]

[servers.<name>]
ghost_sequence = ["REGAIN"]
```

### `username`

Klientens brukernavn. Hvis det ikke er satt, brukes den oppsatte [`nickname`](#nickname).

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
username = ""
```

### `password`

Passordet for å koble til serveren.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
password = ""
```

### `password_keyring`

Les `password` fra [systemets nøkkelring](no-Storing-Passwords-in-the-System-Keyring). Sett denne til `true` for å bruke `servers.<name>.password`. Sett en streng for å bruke et eget oppføringsnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>]
password_keyring = true
```

### `password_file`

Les passordet fra filen på den angitte stien.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
password_file = "/path/to/password-file"
```

### `password_file_first_line_only`

Les `password` bare fra den første linjen i `password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
password_file_first_line_only = true
```

### `password_command`

Kjører kommandoen med `sh` (eller tilsvarende) og leser `password` fra utdataene.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
password_command = ""
```

> [!TIP]
> Flatpak-brukere må gi tilgang til å kjøre kommandoer på verten.
>
> Kjør dette i terminalen:
>
> ```sh
> flatpak override io.github.WoggleSL.Woggle --talk-name=org.freedesktop.Flatpak
> ```
>
> Sett deretter `password_command` til `flatpak-spawn --host <password_command>`

## Ved tilkobling

Innstillinger som styrer hva som settes opp når du kobler til serveren.

### `channels`

En liste over kanaler som skal gås inn i ved tilkobling. Kanaler kan dempes (vises bare i sidefeltet hvis de har en indikator for ulest/highlight) ved å angi dem som `{ name = "#channel", mute = true }`.

```toml
# Type: array of strings
# Values: array of any strings
# Default: not set

[servers.<name>]
channels = ["#foo", { name = "#bar", mute = true }]
```

### `channel_keys`

En tilordning fra kanalnavn til nøkler (passord) for å gå inn i kanaler ved tilkobling.

```toml
# Type: map
# Values: map with string key value
# Default: {}

[servers.<name>]
channel_keys = { "#foo" = "password" }
```

### `channel_keys_keyring`

En tilordning fra kanalnavn til oppføringer i [systemets nøkkelring](no-Storing-Passwords-in-the-System-Keyring). Sett en kanal til `true` for å bruke `servers.<name>.channel_keys.<channel>`. Sett en streng for å bruke et eget oppføringsnavn.

```toml
# Type: map
# Values: map with string key and boolean or string value
# Default: {}

[servers.<name>]
channel_keys_keyring = { "#foo" = true }
```

### `order_channels_by`

Rekkefølgen kanalene listes i sidefeltet for den aktuelle serveren.

- `"name"`: Sorter kanaler bare etter navn, uten å ta hensyn til chantypes (kanalprefikser, f.eks. `#` og `##`).
- `"name-and-prefix"`: Sorter kanaler etter navn, inkludert chantypes.
- `"config"`: Sorter kanaler i den rekkefølgen de står i serverens `channels`-liste.
  Kanaler som ikke står i listen kommer sist, sortert etter standard (`"name"`).

Hvis den ikke er satt, hentes verdien fra sidefeltinnstillingene: [order_channels_by](no-Sidebar#order_channels_by).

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

En liste over queries som skal legges til i sidefeltet ved tilkobling. Queries kan dempes (vises bare i sidefeltet hvis de har en indikator for ulest/highlight) ved å angi dem som `{ name = "#channel", mute = true }`.

```toml
# Type: array of strings
# Values: array of any strings
# Default: not set

[servers.<name>]
queries = ["alice", { name = "bob", mute = true }]
```

### `on_connect`

Kommandoer som kjøres etter at du har koblet til, i den rekkefølgen de er oppgitt. Kommandoen `/delay <seconds>` kan brukes til å legge inn en pause mellom kommandoer.

```toml
# Type: array of string
# Values: array of any strings
# Default: not set

[servers.<name>]
on_connect = ["/msg NickServ IDENTIFY foo bar", "/delay 2", "/join registered-club"]
```

## Funksjoner

Innstillinger som styrer hvordan funksjoner som tilbys av serveren og/eller Woggle brukes.

### `icon`

Innstillinger for serverikoner.

#### `enabled`

Styrer om et eget serverikon skal brukes i sidefeltet.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.icon]
enabled = true
```

<a name="override-url"></a>
#### `override_url`

Overstyr URL-en til serverikonet som serveren annonserer via ISUPPORT.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.icon]
override_url = "https://libera.chat/static/img/libera-color.svg"
```

<a name="sidebar-visibility"></a>
### `sidebar_visibility`

Styrer hvordan serveren først vises i sidefeltet.

```toml
# Type: string
# Values: "expanded", "collapsed"
# Default: "expanded"

[servers.<name>]
sidebar_visibility = "collapsed"
```

### `filters`

Filtrer meldinger etter ulike kriterier.

#### `ignore`

En liste over brukere som skal ignoreres. Brukere kan angis på en av disse fire måtene:

- En streng med den nøyaktige nicken som skal ignoreres i alle sammenhenger (tilsvarende nicker, slik serverens [casemapping](https://modern.ircdocs.horse/#casemapping-parameter) definerer det, ignoreres).
- Et par av bruker og kanal, skrevet som `{ user = "nickname", channel = "#channel" }`, for å ignorere brukeren bare i den angitte kanalen.
- Et regulært uttrykk, skrevet som `{ regex = "pattern" }`, der alle brukere med en nick som treffer det regulære uttrykket ignoreres.
- Et par av regulært uttrykk og kanal, skrevet som `{ regex = "pattern", channel = "#channel" }`, der alle brukere med en nick som treffer det regulære uttrykket ignoreres i den angitte kanalen.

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

En liste over regex som brukes til å filtrere meldinger. Hvis det finnes et treff i meldingsteksten, skjules meldingen.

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

Omdirigerer private `PRIVMSG`-/`NOTICE`-meldinger fra brukere til en annen buffer i stedet for en querybuffer.

Hver oppføring støtter:

- `user` - den private meldingens avsender/mottaker som skal treffes, «\*» angir alle brukere
- `target` - målbuffer for private meldinger som treffer:
  - `{ channel = "#name" }` sender til en kanalbuffer
  - `"server"` sender til serverbufferen
- `follow` - når `true`, sendes meldingen til kanal- eller serverbufferen som har
  fokus på samme server. Faller tilbake til `target` når ingen buffer har
  fokus.

#### `query`

Omdiriger private `PRIVMSG`-meldinger fra bestemte brukere til en annen buffer i stedet for en querybuffer.

Dette endrer bare hvor Woggle viser meldingene. Meldingene er fortsatt private og er ikke synlige for andre brukere i kanalen.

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

Omdiriger private `NOTICE`-meldinger fra bestemte brukere til en annen buffer i stedet for en querybuffer.

Dette endrer bare hvor Woggle viser notice-meldingene. Notice-meldingene er fortsatt private og er ikke synlige for andre brukere i kanalen.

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

Om automatiske forespørsler om [IRCv3 Chat History](https://ircv3.net/specs/extensions/chathistory) skal være på (hvis serveren støtter det). For eksempel å automatisk be om historikk når du går inn i en kanal, fra siste mottatte melding i kanalen.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
automated_chathistory = true
```

### `filehost`

Se [guiden om filehost](no-File-Uploads) for informasjon om bruk. For globale opplastingsinnstillinger, se [File Upload](no-File-Upload).

#### `enabled`

Slå støtte for filehost på eller av for denne serveren.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.filehost]
enabled = true
```

<a name="override-url-1"></a>
#### `override_url`

Overstyr URL-en til filehosten som serveren annonserer via ISUPPORT. Filehosten må være kompatibel med spesifikasjonen `soju.im/filehost`.

Ved tilkobling over TLS avvises vanlige `http://`-URL-er med mindre verten er en loopback-adresse.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost]
override_url = "https://example.org/upload"
```

#### `credentials`

Angi hvilke legitimasjonsopplysninger som skal brukes for filehost. Som standard brukes SASL-opplysningene som brukes for serveren, hvis de er angitt.

```toml
# Type: string or SASL
# Values: "server", "none", or SASL as described in credentials.plain or credentials.external
# Default: "server"

[servers.<name>.filehost]
credentials = "none"
```

##### `credentials.plain`

SASL PLAIN-autentisering med brukernavn og passord, som brukes for filehost i stedet for serverautentisering.

###### `username`

Kontonavnet som brukes til autentisering.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
username = "username"
```

###### `password`

Passordet som hører til kontoen som brukes til autentisering.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
password = "password"
```

###### `password_keyring`

Les `password` fra [systemets nøkkelring](no-Storing-Passwords-in-the-System-Keyring). Sett denne til `true` for å bruke `servers.<name>.filehost.credentials.plain.password`. Sett en streng for å bruke et eget oppføringsnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>.filehost.credentials.plain]
password_keyring = true
```

###### `password_file`

Les `password` fra filen på den angitte stien.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
password_file = "/path/to/password-file"
```

###### `password_file_first_line_only`

Les `password` bare fra den første linjen i `password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.filehost.credentials.plain]
password_file_first_line_only = true
```

###### `password_command`

Kjører kommandoen med `sh` (eller tilsvarende) og leser `password` fra utdataene.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
password_command = ""
```

##### `credentials.external`

SASL EXTERNAL-autentisering bruker et PEM-kodet X509-sertifikat, som brukes for filehost i stedet for serverautentisering. [Referanse](https://libera.chat/guides/certfp).

###### `cert`

Stien til det PEM-kodede X509-brukersertifikatet for EXTERNAL-autentisering.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.external]
cert = "/path/to/your/certificate.pem"
```

###### `key`

Stien til den PEM-kodede PKCS#8-privatnøkkelen for EXTERNAL-autentisering (valgfri).[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.external]
key = "/path/to/your/private_key.pem"
```

### `typing`

Innstillinger for skriveindikator i kanal- og querybuffere på serveren.

#### `share`

Styrer om Woggle deler skrivestatusen din med andre brukere på serveren.

```toml
# Type: boolean
# Values: true, false
# Default: `buffer.typing.share` is used if no value is provided for the server

[servers.<name>.typing]
share = false
```

#### `show`

Styrer om Woggle viser skrivestatus fra andre brukere på serveren.

```toml
# Type: boolean
# Values: true, false
# Default: `buffer.typing.show` is used if no value is provided for the server

[servers.<name>.typing]
show = true
```

### `monitor`

En liste over nicker som skal [overvåkes](https://ircv3.net/specs/extensions/monitor) (hvis serveren støtter IRCv3 Monitor).

> [!NOTE]
> Les mer om å [overvåke brukere](no-Monitor-Users).

```toml
# Type: array of string
# Values: array of any strings
# Default: not set

[servers.<name>]
monitor = ["Foo", "Bar"]
```

### `confirm_message_delivery`

Om og hvor levering av sendte meldinger skal bekreftes, hvis serveren støtter [`echo-message`](https://ircv3.net/specs/extensions/echo-message)

#### `enabled`

Styrer om levering av sendte meldinger skal bekreftes (hvis serveren støtter [`echo-message`](https://ircv3.net/specs/extensions/echo-message)).

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.confirm_message_delivery]
enabled = true
```

#### `exclude`

[Ekskluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der bekreftelse av
levering av sendte meldinger hoppes over. Inkluderingsbetingelser har forrang
over ekskluderingsbetingelser. Du kan også ekskludere alle betingelser ved å sette verdien til
`"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: user & channel inclusion/exclusion conditions
# Default: not set

[servers.<name>.confirm_message_delivery]
exclude = "*"
```

#### `include`

[Inkluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der levering av sendte
meldinger bekreftes. Levering av sendte meldinger bekreftes under alle
betingelser (når det er slått på) med mindre det er eksplisitt ekskludert, så denne innstillingen er bare
relevant sammen med innstillingen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: user & channel inclusion/exclusion conditions
# Default: not set

[servers.<name>.confirm_message_delivery]
include = { channels = ["#woggle"] }
```

### `who_poll_enabled`

Om WHO-polling er slått på (brukes til å vise borte-status på servere som ikke støtter [away-notify](https://ircv3.net/specs/extensions/away-notify)).

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
who_poll_enabled = true
```

### `who_poll_interval`

WHO-pollingintervall (i sekunder) for servere uten [away-notify](https://ircv3.net/specs/extensions/away-notify). Nærmere bestemt tiden mellom hver enkelt WHO-forespørsel. Økes automatisk hvis serveren sender en melding om rate-limiting. Når serveren ikke støtter SAFERATE (og [anti-flood-beskyttelsen](#anti_flood) er på), økes `who_poll_interval` til mer enn det dobbelte av [`anti_flood`](#anti_flood) hvis den ikke allerede er det.

```toml
# Type: integer
# Values: 1 .. 3600
# Default: 2

[servers.<name>]
who_poll_interval = 2
```

<a name="who-poll-in-flight-limit"></a>
### `who_poll_in_flight_limit`

Når `no-implicit-names` er forespurt fra og bekreftet av serveren, styrer denne innstillingen hvor mange automatiske `WHO`-forespørsler som sendes samtidig. Ellers ignoreres denne innstillingen, og bare én automatisk `WHO`-forespørsel er aktiv om gangen. Som standard er `no-implicit-names` [ikke forespurt fra servere](#do-not-request).

```toml
# Type: integer
# Values: 1 .. 64
# Default: 8

[servers.<name>]
do_not_request = []
who_poll_in_flight_limit = 1
```

> [!WARNING]
> Å bruke en verdi høyere enn `1` på noen nettverk (f.eks. Libera) kan gi en midlertidig ban hvis du går inn i flere kanaler med mange brukere samtidig.

<a name="do-not-request"></a>
### `do_not_request`

[IRCv3-funksjoner (capabilities)](https://ircv3.net/irc/) som **ikke** skal forespørres fra serveren.

Med unntak av `no-implicit-names` forespørres alle [støttede IRCv3-funksjoner](https://github.com/squidowl/halloy#ircv3-capabilities) (Woggle støtter de samme som Halloy) som er tilgjengelige, som standard.

```toml
# Type: array of strings
# Values: "account-notify", "away-notify", "batch", "bouncer-networks", "chathistory", "chghost", "echo-message", "event-playback", "extended-join", "extended-monitor", "invite-notify", "labeled-response", "message-tags", "message-redaction", "multiline", "multi-prefix", "metadata", "no-implicit-names", "read-marker", "sasl", "server-time", "setname", "userhost-in-names", "whoami"
# Default: ["no-implicit-names"]

[servers.<name>]
do_not_request = ["no-implicit-names", "labeled-response"]
```

> [!NOTE]
> For å forespørre `no-implicit-names` fra serveren utelater du den fra `do_not_request`.
>
> ```toml
> # Example: Requests `no-implicit-names` but not `labeled-response`.
> [servers.<name>]
> do_not_request = ["labeled-response"]
> ```

> [!WARNING]
> Når du slår på `no-implicit-names`, må nikklistene i kanalene fylles med `WHO`-forespørsler. Noen nettverk kan også kreve lavere verdier for [`who_poll_in_flight_limit`](no-Servers#who-poll-in-flight-limit).

## `networks`

Bruk `networks` for å endre innstillinger for enkeltnettverk på en bouncer.

```toml
# Type: map of network names to server settings
# Default: not set

[servers.home.networks.libera.filters]
ignore = ["Guest9702"]
```

Her er `home` servernavnet som er gitt til bouncerne i Woggles konfigurasjonsfil,
og `libera` er nettverksnavnet slik det er satt opp på bouncerne. Nettverksnavn
skiller ikke mellom store og små bokstaver.

Nettverket bruker innstillingene fra `[servers.home]` med mindre du overstyrer dem.

Du kan bruke `enabled = false` for å skjule et nettverk og koble Woggle fra det
(dette slår ikke av nettverket på bouncerne). Hvis du endrer `enabled` tilbake til
`true`, kobles Woggle til nettverket igjen.

Du kan også overstyre:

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

Se [Koble til med soju](no-Connect-with-soju#sett-opp-enkeltnettverk)
for et eksempel.

## `irc_protocol_log`

Logger **alle** IRC-meldinger som mottas fra og sendes til serveren (loggførte meldinger kan inneholde sensitiv informasjon og lagres i klartekst). Loggfilene finner du her:

* Windows: `%AppData%\Roaming\woggle\irc_protocol_logs\<name>\`
* macOS: `~/Library/Application Support/woggle/irc_protocol_logs/<name>/` eller `$HOME/.local/share/woggle/irc_protocol_logs/<name>/`
* Linux: `$XDG_DATA_HOME/woggle/irc_protocol_logs/<name>/`, `$HOME/.local/share/woggle/irc_protocol_logs/<name>/` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/data/woggle/irc_protocol_logs/<name>/` (Flatpak)

> [!NOTE]
> Hvis serveren er koblet til via en bouncer, ligger serverens loggmappe under bouncerens navn.

> [!WARNING]
> Å endre en hvilken som helst innstilling i denne seksjonen utløser frakobling og ny tilkobling hvis forbindelsen til serveren er aktiv.

### `enabled`

Styrer om IRC-meldinger loggføres.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>.irc_protocol_log]
enabled = true
```

### `format`

Formatet som brukes til å loggføre IRC-meldinger.

| `format`       | **Sendte meldinger**                    | **Mottatte meldinger**                  |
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

Tidssonen som brukes for tidsstempler fra Woggle i loggene og i filnavnene deres. `"local"` bruker systemets lokale tidssone, og `"utc"` bruker UTC (kan være vanskeligere å lese, men er stabil hvis systemet bytter tidssone).

```toml
# Type: string
# Values: "local", "utc"
# Default: "local"

[servers.<name>.irc_protocol_log]
timestamp = "utc"
```

[^1]: Windows-stier bør vanligvis angis som literale strenger (f.eks. `'C:\Users\Default\'`). Ellers må katalogskilletegnene escapes (f.eks. `"C:\\Users\\Default\\"`).

[^2]: Relative stier får konfigurasjonsmappen som prefiks (altså: hvis du har config.toml i `/home/me/.config/woggle/config.toml`, blir stien `.passwd/libera` omgjort til `/home/me/.config/woggle/.passwd/libera`).
