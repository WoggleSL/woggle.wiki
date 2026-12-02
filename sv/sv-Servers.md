# Servrar

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Servers)

Du kan definiera flera serversektioner i konfigurationsfilen. Varje serversektion måste ha ett unikt namn, som används som identifierare i formatet `[servers.<name>]`.

Exempel finns i följande guider:

- [Exempel på serverkonfigurationer](sv-Example-Server-Configurations)
- [Flera servrar](sv-Multiple-Servers)
- [Ansluta med soju](sv-Connect-with-soju)
- [Ansluta med ZNC](sv-Connect-with-ZNC)

## Anslutning

Inställningar som styr hur anslutningen görs och hålls igång.

### `server`

Servern att ansluta till. Ska inte innehålla protokoll, port, användarnamn eller lösenord (alltså ska det se ut som `"irc.libera.chat"`, inte `"ircs://irc.libera.chat:6697"`).

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
server = "irc.libera.chat"
```

### `port`

Porten att ansluta på. Om du vill använda en port utan kryptering som 6667 MÅSTE du också ändra inställningen `use_tls`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: based on connection parameters, see table

[servers.<name>]
port = 6697
```

> [!NOTE]
> Om du lämnar `port` osatt väljs standardportar utifrån värdena för `use_tls` och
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

Om TLS ska användas. Woggle använder de säkra protokoll- och chifferssvitsstandardvärden
som rustls ger. Se
[TLS compatibility and troubleshooting](sv-TLS-Troubleshooting) för detaljer och kommandon
som kan användas för att testa en server.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
use_tls = true
```

### `dangerously_accept_invalid_certs`

När värdet är `true` hoppas all certifikatvalidering över. Det aktiverar inte
protokollversioner, chiffersviter, signaturalgoritmer eller metoder för
nyckelutbyte som inte stöds. Se
[TLS compatibility and troubleshooting](sv-TLS-Troubleshooting) för mer information.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>]
dangerously_accept_invalid_certs = false
```

### `root_cert_path`

Sökvägen till rot-TLS-certifikatet för den här servern i PEM-format.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
root_cert_path = ""
```

### `use_websocket`

Om anslutningen ska göras med IRCv3 WebSocket-transport. När det är på ansluter Woggle till `ws://` om [`use_tls`](#use_tls) är `false`, och `wss://` om [`use_tls`](#use_tls) är `true`.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>]
use_websocket = false
```

### `websocket_path`

WebSocket-förfrågans sökväg. För soju HTTPS-lyssnare eller omvända proxyer är det oftast `"/socket"`.

```toml
# Type: string
# Values: any path
# Default: "/"

[servers.<name>]
websocket_path = "/"
```

### `websocket_ping_time`

Intervallet i sekunder mellan WebSocket-pingar när [`use_websocket`](#use_websocket) är `true`. Pingar skickas regelbundet, oavsett IRC-trafik, utöver de vanliga IRC-pingarna som styrs av [`ping_time`](#ping_time).

```toml
# Type: integer
# Values: any positive integer
# Default: 60

[servers.<name>]
websocket_ping_time = 60
```

### `proxy`

Egen proxy för angiven server

Logiken är följande:

- Om en serverproxy anges används den.
- Om ingen serverproxy anges används den globala proxyn.
- Om ingen global proxy anges används en vanlig anslutning.

Konfigurationssyntaxen och de proxytyper som stöds liknar den globala [Proxy](sv-Proxy) men hör till den aktuella `servers.<name>`:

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

Med `password_keyring = true` använder Woggle `servers.<name>.proxy.http.password` eller `servers.<name>.proxy.socks5.password`. Se [guiden om systemets nyckelring](sv-Storing-Passwords-in-the-System-Keyring).

### `autoconnect`

Om Woggle ska ansluta till servern när Woggle startas eller när anslutningsuppgifterna i serverkonfigurationen ändras.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
autoconnect = true
```

### `reconnect_delay`

Tid i sekunder innan Woggle försöker ansluta till servern igen efter att anslutningen brutits.

```toml
# Type: integer
# Values: any positive integer
# Default: 10

[servers.<name>]
reconnect_delay = 10
```

### `max_connection_attempts`

Högsta antal anslutningsförsök innan autoanslutning stängs av, eller `"unlimited"` för obegränsat antal försök. Anslutningsförsök kan startas om manuellt från snabbmenyn (högerklicksmenyn) på serverbufferten.

```toml
# Type: integer
# Values: any positive integer or "unlimited"
# Default: 10

[servers.<name>]
max_connection_attempts = 10
```

### `ping_time`

Tid i sekunder av inaktivitet innan klienten pingar servern.

```toml
# Type: integer
# Values: any positive integer
# Default: 180

[servers.<name>]
ping_time = 180
```

### `ping_timeout`

Tid i sekunder att vänta på ett pingsvar innan Woggle försöker ansluta igen.

```toml
# Type: integer
# Values: any positive integer
# Default: 20

[servers.<name>]
ping_timeout = 20
```

### `anti_flood`

Parametrar som styr hur snabbt meddelanden skickas till servrar utan [SAFERATE](https://github.com/ircv3/ircv3-specifications/pull/556).

#### `rate`

Tiden (i millisekunder) mellan meddelanden som skickas till servrar utan SAFERATE. Tidpunkterna garanteras inte exakt: små grupper av meddelanden kan tillåtas skickas snabbare, meddelanden kan fördröjas för att skickas i grupp, automatiska meddelanden ingår i kön (de flesta med lägre prioritet än användarens meddelanden) och så vidare.

```toml
# Type: integer
# Values: 100 .. 60000
# Default: 2000

[servers.<name>]
anti_flood.rate = 2000
```

#### `burst`

Största antal meddelanden som får skickas i en skur till servrar utan SAFERATE. Hur ofta skurar kan skickas styrs av [`anti_flood.rate`](#rate).

```toml
# Type: integer
# Values: 1 .. 32
# Default: 6

[servers.<name>]
anti_flood.burst = 2
```

## Användare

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

Alternativa nick för klienten, om standardnicket är upptaget.

```toml
# Type: array of strings
# Values: array of any strings
# Default: not set

[servers.<name>]
alt_nicks = ["Foo", "Bar"]
```

### `realname`

Klientens riktiga namn.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
realname = ""
```

### `metadata`

Sätt värden för metadatanycklar (`"display-name"`, `"avatar"`, `"pronouns"`, `"homepage"`, `"color"` eller `"status"`).

```toml
# Type: map
# Values: metadata key & string value key-value pairs
# Default: not set

[servers.<name>]
metadata = { pronouns = "they/them" }
```

| **Nyckel**     | **Användning i Woggle** | **Värdeformat** | **Exempelvärde** |
| -------------- | ------------------------- | ---------------- | ----------------- |
| `avatar`       | Avatar som visas i användarens snabbmeny | URL till en bild, med valfri {size}-ersättning som anger storleken att läsa in i pixlar | `https://example.com/avatar/{size}/asdf.jpg` |
| `color`        | Färg som används för att styla nicket ([`display.adapt_metadata_colors`](sv-Display#adapt_metadata_colors)), och visas i användarens snabbmeny | Sex hexadecimala siffror i HTML-stil | `#800040` |
| `display-name` | Namn som kan visas som användarens huvudsakliga identifierare ([`display.nickname`](sv-Display#nickname) & [`display.nicklist_nickname`](sv-Display#nicklist_nickname)), och visas i användarens snabbmeny | Valfri sträng | Cio Cioelle Estrella Von Maximus the Third |
| `homepage`     | Visas som en klickbar länk i användarens snabbmeny | Valfri URL | `https:://personal-site.meow/` |
| `pronouns`     | Pronomen som kan visas vid användarens namn ([`display.nickname`](sv-Display#nickname) & [`display.nicklist_nickname`](sv-Display#nicklist_nickname)), och visas i användarens snabbmeny | Valfri sträng | `she/her (妳/她)` |
| `status`       | Visas i användarens snabbmeny | Valfri sträng | `awaiting a new life in the off-world colonies` |

Fler detaljer finns i IRCv3-registret för [användarmetadata](https://ircv3.net/registry.html#user-metadata).

> [!NOTE]
> Hur du ställer in prenumerationer på metadatanycklar står under [`metadata`](sv-Metadata).

### `umodes`

Mode-sträng för användaren som sätts vid anslutning.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
umodes = "+RB-x"
```

## Autentisering

Inställningar som styr hur Woggle autentiserar mot servern.

<a name="sasl-plain"></a>
### `sasl.plain`

SASL PLAIN-autentisering med användarnamn och lösenord. Se [guiden från Libera.Chat](https://libera.chat/guides/sasl) för mer information.

#### `username`

Kontonamnet som används för autentisering. Om det inte är satt används det konfigurerade [`nickname`](#nickname).

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
username = "username"
```

#### `password`

Lösenordet som hör till kontot som används för autentisering.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
password = "password"
```

#### `password_keyring`

Läs `password` från [systemets nyckelring](sv-Storing-Passwords-in-the-System-Keyring). Sätt värdet till `true` för att använda `servers.<name>.sasl.plain.password`. Sätt en sträng för att använda ett eget postnamn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>.sasl.plain]
password_keyring = true
```

#### `password_file`

Läs `password` från filen på angiven sökväg.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
password_file = "/path/to/password-file"
```

#### `password_file_first_line_only`

Läs `password` bara från första raden i `password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.sasl.plain]
password_file_first_line_only = true
```

#### `password_command`

Kör kommandot med `sh` (eller motsvarande) och läser `password` från utdata.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.plain]
password_command = ""
```

#### `disconnect_on_failure`

Koppla från servern om SASL-autentiseringen misslyckas. Det är bra på servrar som sätter en värdnamnsmask efter identifiering, som Libera.Chat. Utan det här alternativet skulle en misslyckad SASL-autentisering leda till att du ansluter med ditt riktiga IP/värdnamn exponerat.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.sasl.plain]
disconnect_on_failure = false
```

<a name="sasl-external"></a>
### `sasl.external`

SASL EXTERNAL-autentisering använder ett PEM-kodat X509-certifikat.

Se [guiden från Libera.Chat](https://libera.chat/guides/certfp) för mer information.

I vissa nätverk kan `sasl.external` heta [SSL + CertFP](https://www.oftc.net/NickServ/CertFP/#automatically-identifying-using-ssl--certfp).

> [!TIP]
> Har du problem med att registrera ett nytt certifikat? Se [`disconnect_on_failure`](#disconnect_on_failure).

#### `cert`

Sökvägen till PEM-kodat X509-användarcertifikat för extern autentisering.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.external]
cert = "/path/to/your/certificate.pem"
```

#### `key`

Sökvägen till PEM-kodad PKCS#8-privat nyckel för extern autentisering (valfri).[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.sasl.external]
key = "/path/to/your/private_key.pem"
```

#### `disconnect_on_failure`

Koppla från servern om SASL-autentiseringen misslyckas. Det är bra på servrar som sätter en värdnamnsmask efter identifiering, som Libera.Chat.

> [!WARNING]
> Med det här alternativet satt till `false` kan en misslyckad SASL-autentisering leda till att du ansluter med ditt riktiga IP/värdnamn exponerat.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.sasl.external]
disconnect_on_failure = false
```

> [!TIP]
> Om du får omedelbara frånkopplingar när du använder ett oregistrerat certifikatsavtryck måste du sätta `disconnect_on_failure` till `false` innan du går vidare med registreringen av avtrycket.
>
> Om det inte behövs, sätt tillbaka `disconnect_on_failure` till `true` efteråt.

### `nick_password`

Klientens NICKSERV-lösenord. När det går rekommenderar vi att du använder [`sasl.plain`](#sasl-plain) eller [`sasl.external`](#sasl-external) i stället för NICKSERV.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
nick_password = ""
```

### `nick_password_keyring`

Läs `nick_password` från [systemets nyckelring](sv-Storing-Passwords-in-the-System-Keyring). Sätt värdet till `true` för att använda `servers.<name>.nick_password`. Sätt en sträng för att använda ett eget postnamn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>]
nick_password_keyring = true
```

### `nick_password_file`

Läs `nick_password` från filen på angiven sökväg.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
nick_password_file = "/path/to/nick-password-file"
```

### `nick_password_file_first_line_only`

Läs `nick_password` bara från första raden i `nick_password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
nick_password_file_first_line_only = true
```

### `nick_password_command`

Kör kommandot med `sh` (eller motsvarande) och läser `nick_password` från utdata.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
nick_password_command = ""
```

### `nick_identify_syntax`

Serverns syntax för NICKSERV IDENTIFY.

```toml
# Type: string
# Values: "nick-password", "password-nick"
# Default: not set

[servers.<name>]
nick_identify_syntax = ""
```

### `should_ghost`

Om klienten ska använda NickServ GHOST för att ta tillbaka sitt primära nick om det används.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>]
should_ghost = false
```

### `ghost_sequence`

Kommandot/kommandona som ska skickas till NickServ för att återfå ett nick.

```toml
# Type: array of strings
# Values: array of any strings
# Default: ["REGAIN"]

[servers.<name>]
ghost_sequence = ["REGAIN"]
```

### `username`

Klientens användarnamn. Om det inte är satt används det konfigurerade [`nickname`](#nickname).

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
username = ""
```

### `password`

Lösenordet för att ansluta till servern.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
password = ""
```

### `password_keyring`

Läs `password` från [systemets nyckelring](sv-Storing-Passwords-in-the-System-Keyring). Sätt värdet till `true` för att använda `servers.<name>.password`. Sätt en sträng för att använda ett eget postnamn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>]
password_keyring = true
```

### `password_file`

Läs lösenordet från filen på angiven sökväg.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
password_file = "/path/to/password-file"
```

### `password_file_first_line_only`

Läs `password` bara från första raden i `password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
password_file_first_line_only = true
```

### `password_command`

Kör kommandot med `sh` (eller motsvarande) och läser `password` från utdata.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>]
password_command = ""
```

> [!TIP]
> Flatpak-användare måste ge åtkomst till värdens kommandon.
>
> Kör följande i terminalen:
>
> ```sh
> flatpak override io.github.WoggleSL.Woggle --talk-name=org.freedesktop.Flatpak
> ```
>
> Sätt sedan `password_command` till `flatpak-spawn --host <password_command>`

## Vid anslutning

Inställningar som styr hur tillståndet sätts när du ansluter till servern.

### `channels`

En lista med kanaler att gå in i vid anslutning. Kanaler kan tystas (visas bara i sidopanelen om de har en indikator för oläst/highlight) genom att ange dem som `{ name = "#channel", mute = true }`.

```toml
# Type: array of strings
# Values: array of any strings
# Default: not set

[servers.<name>]
channels = ["#foo", { name = "#bar", mute = true }]
```

### `channel_keys`

En mappning från kanalnamn till nycklar (lösenord) för att gå in vid anslutning.

```toml
# Type: map
# Values: map with string key value
# Default: {}

[servers.<name>]
channel_keys = { "#foo" = "password" }
```

### `channel_keys_keyring`

En mappning från kanalnamn till poster i [systemets nyckelring](sv-Storing-Passwords-in-the-System-Keyring). Sätt en kanal till `true` för att använda `servers.<name>.channel_keys.<channel>`. Sätt en sträng för att använda ett eget postnamn.

```toml
# Type: map
# Values: map with string key and boolean or string value
# Default: {}

[servers.<name>]
channel_keys_keyring = { "#foo" = true }
```

### `order_channels_by`

Ordning för kanaler som listas i sidopanelen för den aktuella servern.

- `"name"`: Sortera kanaler bara efter namn, utan hänsyn till kanaltyper (kanalprefix, t.ex. `#` och `##`).
- `"name-and-prefix"`: Sortera kanaler efter namn inklusive kanaltyper.
- `"config"`: Sortera kanaler i den ordning de står i serverns `channels`-lista.
  Kanaler som inte finns i listan hamnar sist, sorterade med standardsorteringen (`"name"`).

Om den inte är satt hämtas värdet från sidopanelens konfiguration: [order_channels_by](sv-Sidebar#order_channels_by).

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

En lista med queries att lägga till i sidopanelen vid anslutning. Queries kan tystas (visas bara i sidopanelen om de har en indikator för oläst/highlight) genom att ange dem som `{ name = "#channel", mute = true }`.

```toml
# Type: array of strings
# Values: array of any strings
# Default: not set

[servers.<name>]
queries = ["alice", { name = "bob", mute = true }]
```

### `on_connect`

Kommandon som körs när anslutningen är klar, i den ordning de anges. Kommandot `/delay <seconds>` kan användas för att lägga in en fördröjning mellan kommandon.

```toml
# Type: array of string
# Values: array of any strings
# Default: not set

[servers.<name>]
on_connect = ["/msg NickServ IDENTIFY foo bar", "/delay 2", "/join registered-club"]
```

## Funktioner

Inställningar som styr hur funktioner som servern och/eller Woggle erbjuder används.

### `icon`

Inställningar för servericoner.

#### `enabled`

Styr om en egen servericon ska användas i sidopanelen.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.icon]
enabled = true
```

<a name="override-url"></a>
#### `override_url`

Åsidosätt URL:en till servericonen som servern annonserar via ISUPPORT.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.icon]
override_url = "https://libera.chat/static/img/libera-color.svg"
```

<a name="sidebar-visibility"></a>
### `sidebar_visibility`

Styr serverns första synlighet i sidopanelen.

```toml
# Type: string
# Values: "expanded", "collapsed"
# Default: "expanded"

[servers.<name>]
sidebar_visibility = "collapsed"
```

### `filters`

Filtrera meddelanden efter olika kriterier.

#### `ignore`

En lista med användare att ignorera. Användare kan identifieras på något av de här fyra sätten:

- En sträng med det exakta nicket som ska ignoreras i alla sammanhang (likvärdiga nick, enligt serverns [casemapping](https://modern.ircdocs.horse/#casemapping-parameter), ignoreras).
- Ett par av användare och kanal, skrivet som `{ user = "nickname", channel = "#channel" }`, för att bara ignorera användaren i den angivna kanalen.
- Ett reguljärt uttryck, skrivet som `{ regex = "pattern" }`, där alla användare vars nick matchar det reguljära uttrycket ignoreras.
- Ett par av reguljärt uttryck och kanal, skrivet som `{ regex = "pattern", channel = "#channel" }`, där alla användare vars nick matchar det reguljära uttrycket ignoreras i den angivna kanalen.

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

En lista med reguljära uttryck som används för att filtrera meddelanden. Om en träff hittas i meddelandetexten döljs meddelandet.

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

Dirigerar om privat `PRIVMSG`-/`NOTICE`-trafik från användare till en annan buffert i stället för en querybuffert.

Varje post stöder:

- `user` - den avsändare/mottagare av privata meddelanden som ska matchas, "\*" anger alla användare
- `target` - målbuffert för matchande privata meddelanden:
  - `{ channel = "#name" }` dirigerar till en kanalbuffert
  - `"server"` dirigerar till serverbufferten
- `follow` - när värdet är `true` dirigeras till den kanal- eller serverbuffert som just nu har fokus
  på samma server. Faller tillbaka på `target` när ingen buffert
  har fokus.

#### `query`

Dirigera om privat `PRIVMSG`-trafik från vissa användare till en annan buffert i stället för en querybuffert.

Det ändrar bara var Woggle visar meddelandena. Meddelandena är fortfarande privata och syns inte för andra användare i kanalen.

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

Dirigera om privat `NOTICE`-trafik från vissa användare till en annan buffert i stället för en querybuffert.

Det ändrar bara var Woggle visar notiserna. Notiserna är fortfarande privata och syns inte för andra användare i kanalen.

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

Om automatiska förfrågningar om [IRCv3 Chat History](https://ircv3.net/specs/extensions/chathistory) ska göras (om servern stöder det). Till exempel att automatiskt begära historik sedan det senast mottagna meddelandet i kanalen när du går in i en kanal.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
automated_chathistory = true
```

### `filehost`

Se [guiden om filhost](sv-File-Uploads) för användning. För globala uppladdningsalternativ se [File Upload](sv-File-Upload).

#### `enabled`

Slå på eller av stöd för filhost för den här servern.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.filehost]
enabled = true
```

<a name="override-url-1"></a>
#### `override_url`

Åsidosätt URL:en till filhosten som servern annonserar via ISUPPORT. Filhosten måste vara kompatibel med specifikationen `soju.im/filehost`.

Vid anslutning över TLS avvisas vanliga `http://`-URL:er om inte värden är en loopback-adress.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost]
override_url = "https://example.org/upload"
```

#### `credentials`

Ange vilka inloggningsuppgifter som ska användas för filhost. Som standard används SASL-uppgifterna för servern, om de har angetts.

```toml
# Type: string or SASL
# Values: "server", "none", or SASL as described in credentials.plain or credentials.external
# Default: "server"

[servers.<name>.filehost]
credentials = "none"
```

##### `credentials.plain`

SASL PLAIN-autentisering med användarnamn och lösenord, att användas för filhost i stället för serverautentisering.

###### `username`

Kontonamnet som används för autentisering.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
username = "username"
```

###### `password`

Lösenordet som hör till kontot som används för autentisering.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
password = "password"
```

###### `password_keyring`

Läs `password` från [systemets nyckelring](sv-Storing-Passwords-in-the-System-Keyring). Sätt värdet till `true` för att använda `servers.<name>.filehost.credentials.plain.password`. Sätt en sträng för att använda ett eget postnamn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

[servers.<name>.filehost.credentials.plain]
password_keyring = true
```

###### `password_file`

Läs `password` från filen på angiven sökväg.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
password_file = "/path/to/password-file"
```

###### `password_file_first_line_only`

Läs `password` bara från första raden i `password_file`.

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.filehost.credentials.plain]
password_file_first_line_only = true
```

###### `password_command`

Kör kommandot med `sh` (eller motsvarande) och läser `password` från utdata.

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.plain]
password_command = ""
```

##### `credentials.external`

SASL EXTERNAL-autentisering använder ett PEM-kodat X509-certifikat, att användas för filhost i stället för serverautentisering. [Referens](https://libera.chat/guides/certfp).

###### `cert`

Sökvägen till PEM-kodat X509-användarcertifikat för extern autentisering.[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.external]
cert = "/path/to/your/certificate.pem"
```

###### `key`

Sökvägen till PEM-kodad PKCS#8-privat nyckel för extern autentisering (valfri).[^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[servers.<name>.filehost.credentials.external]
key = "/path/to/your/private_key.pem"
```

### `typing`

Skrivinställningar för kanal- och querybuffertar på servern.

#### `share`

Styr om Woggle delar din skrivstatus med andra användare på servern.

```toml
# Type: boolean
# Values: true, false
# Default: `buffer.typing.share` is used if no value is provided for the server

[servers.<name>.typing]
share = false
```

#### `show`

Styr om Woggle visar skrivstatus från andra användare på servern.

```toml
# Type: boolean
# Values: true, false
# Default: `buffer.typing.show` is used if no value is provided for the server

[servers.<name>.typing]
show = true
```

### `monitor`

En lista med nick att [bevaka](https://ircv3.net/specs/extensions/monitor) (om IRCv3 Monitor stöds av servern).

> [!NOTE]
> Läs mer om [att bevaka användare](sv-Monitor-Users).

```toml
# Type: array of string
# Values: array of any strings
# Default: not set

[servers.<name>]
monitor = ["Foo", "Bar"]
```

### `confirm_message_delivery`

Om och var leverans av skickade meddelanden ska bekräftas, om servern stöder [`echo-message`](https://ircv3.net/specs/extensions/echo-message)

#### `enabled`

Styr om leverans av skickade meddelanden ska bekräftas (om servern stöder [`echo-message`](https://ircv3.net/specs/extensions/echo-message)).

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>.confirm_message_delivery]
enabled = true
```

#### `exclude`

[Uteslutningsvillkor](sv-Inclusion-Exclusion-Conditions) där bekräftelse av
leverans av skickade meddelanden hoppas över. Inkluderingsvillkor går före
uteslutningsvillkor. Du kan också utesluta alla villkor genom att sätta värdet till
`"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: user & channel inclusion/exclusion conditions
# Default: not set

[servers.<name>.confirm_message_delivery]
exclude = "*"
```

#### `include`

[Inkluderingsvillkor](sv-Inclusion-Exclusion-Conditions) där leverans av skickade
meddelanden bekräftas. Leverans av skickade meddelanden bekräftas i alla
villkor (när det är på) om de inte uttryckligen utesluts, så den här inställningen spelar bara roll
tillsammans med inställningen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: user & channel inclusion/exclusion conditions
# Default: not set

[servers.<name>.confirm_message_delivery]
include = { channels = ["#woggle"] }
```

### `who_poll_enabled`

Om WHO-polling ska vara på (används för att visa frånvarostatus på servrar som inte stöder [away-notify](https://ircv3.net/specs/extensions/away-notify)).

```toml
# Type: boolean
# Values: true, false
# Default: true

[servers.<name>]
who_poll_enabled = true
```

### `who_poll_interval`

Intervall för WHO-polling (i sekunder) för servrar utan [away-notify](https://ircv3.net/specs/extensions/away-notify). Närmare bestämt tiden mellan enskilda WHO-förfrågningar. Ökas automatiskt om servern skickar ett meddelande om hastighetsbegränsning. När servern inte stöder SAFERATE (och [skydd mot översvämning](#anti_flood) är på) ökas `who_poll_interval` till mer än dubbla [`anti_flood`](#anti_flood) om det inte redan är det.

```toml
# Type: integer
# Values: 1 .. 3600
# Default: 2

[servers.<name>]
who_poll_interval = 2
```

<a name="who-poll-in-flight-limit"></a>
### `who_poll_in_flight_limit`

När `no-implicit-names` begärs från och bekräftas av servern styr den här inställningen antalet automatiska `WHO`-förfrågningar som skickas samtidigt. I övrigt ignoreras inställningen och bara en automatisk `WHO`-förfrågan är aktiv åt gången. Som standard [begärs inte `no-implicit-names` från servrar](#do-not-request).

```toml
# Type: integer
# Values: 1 .. 64
# Default: 8

[servers.<name>]
do_not_request = []
who_poll_in_flight_limit = 1
```

> [!WARNING]
> Ett värde över `1` i vissa nätverk (t.ex. Libera) kan ge en tillfällig ban om du går in i flera mycket befolkade kanaler i en omgång.

<a name="do-not-request"></a>
### `do_not_request`

[IRCv3-förmågor](https://ircv3.net/irc/) som **inte** ska begäras från servern.

Med undantag för `no-implicit-names` begärs alla [IRCv3-förmågor som stöds](https://github.com/squidowl/halloy#ircv3-capabilities) (Woggle stöder samma som Halloy) och som finns tillgängliga som standard.

```toml
# Type: array of strings
# Values: "account-notify", "away-notify", "batch", "bouncer-networks", "chathistory", "chghost", "echo-message", "event-playback", "extended-join", "extended-monitor", "invite-notify", "labeled-response", "message-tags", "message-redaction", "multiline", "multi-prefix", "metadata", "no-implicit-names", "read-marker", "sasl", "server-time", "setname", "userhost-in-names", "whoami"
# Default: ["no-implicit-names"]

[servers.<name>]
do_not_request = ["no-implicit-names", "labeled-response"]
```

> [!NOTE]
> För att begära `no-implicit-names` från servern, utelämna den från `do_not_request`.
>
> ```toml
> # Example: Requests `no-implicit-names` but not `labeled-response`.
> [servers.<name>]
> do_not_request = ["labeled-response"]
> ```

> [!WARNING]
> När du aktiverar `no-implicit-names` måste nicklistorna i kanaler fyllas med `WHO`-förfrågningar. Vissa nätverk kan också kräva lägre värden för [`who_poll_in_flight_limit`](sv-Servers#who-poll-in-flight-limit).

## `networks`

Använd `networks` för att ändra inställningar för enskilda nätverk på en bouncer.

```toml
# Type: map of network names to server settings
# Default: not set

[servers.home.networks.libera.filters]
ignore = ["Guest9702"]
```

Här är `home` servernamnet som är angivet för bouncern i Woggles konfigurationsfil,
och `libera` är nätverksnamnet som det är konfigurerat på bouncern. Nätverksnamn
skiljer inte på stora och små bokstäver.

Nätverket använder inställningarna från `[servers.home]` om du inte åsidosätter dem.

Du kan använda `enabled = false` för att dölja ett nätverk och koppla bort Woggle från det
(det stänger inte av nätverket på bouncern). Om du sätter tillbaka `enabled` till
`true` ansluter Woggle till nätverket igen.

Du kan också åsidosätta:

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

Se [Ansluta med soju](sv-Connect-with-soju#konfigurera-enskilda-nätverk)
för ett exempel.

## `irc_protocol_log`

Loggar över **alla** IRC-meddelanden som tas emot från och skickas till servern (loggade meddelanden kan innehålla känslig information och lagras som vanlig text). Loggfilerna finns i:

* Windows: `%AppData%\Roaming\woggle\irc_protocol_logs\<name>\`
* macOS: `~/Library/Application Support/woggle/irc_protocol_logs/<name>/` eller `$HOME/.local/share/woggle/irc_protocol_logs/<name>/`
* Linux: `$XDG_DATA_HOME/woggle/irc_protocol_logs/<name>/`, `$HOME/.local/share/woggle/irc_protocol_logs/<name>/` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/data/woggle/irc_protocol_logs/<name>/` (Flatpak)

> [!NOTE]
> Om servern är ansluten via en bouncer läggs serverns loggmapp under bouncerns namn.

> [!WARNING]
> Om du ändrar någon inställning i den här sektionen kopplas du från och ansluter igen om anslutningen till servern är aktiv.

### `enabled`

Styr om IRC-meddelanden loggas.

```toml
# Type: boolean
# Values: true, false
# Default: false

[servers.<name>.irc_protocol_log]
enabled = true
```

### `format`

Format som används för att logga IRC-meddelanden.

| `format`       | **Skickade meddelanden**                | **Mottagna meddelanden**                |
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

Tidszon som används för tidsstämplar som Woggle skapar i loggarna och deras filnamn. `"local"` använder systemets lokala tidszon och `"utc"` använder UTC (kan vara svårare att förstå, men är stabilt om systemet byter tidszon).

```toml
# Type: string
# Values: "local", "utc"
# Default: "local"

[servers.<name>.irc_protocol_log]
timestamp = "utc"
```

[^1]: Sökvägar i Windows bör oftast anges som literala strängar (t.ex. `'C:\Users\Default\'`), annars måste katalogseparatorerna skrivas med escape (t.ex. `"C:\\Users\\Default\\"`).

[^2]: Relativa sökvägar får konfigurationsmappen som prefix (om din config.toml ligger i `/home/me/.config/woggle/config.toml` omvandlas sökvägen `.passwd/libera` till `/home/me/.config/woggle/.passwd/libera`).
