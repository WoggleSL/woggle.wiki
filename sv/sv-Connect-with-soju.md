# Ansluta med soju

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Connect-with-soju)

Woggle stöder två olika sätt att ansluta till en [**soju**](https://soju.im/)-bouncer

1. Automatisk identifiering av nätverk med tillägget [`bouncer-networks`](https://codeberg.org/emersion/soju/src/branch/master/doc/ext/bouncer-networks.md)
2. Manuell konfiguration per nätverk (äldre)

> [!TIP]
> Vi rekommenderar starkt att du [konfigurerar](https://soju.im/doc/soju.1.html#CONFIG_FILE) soju med `message-store`-drivrutinen `db`:
> ```
> message-store db
> ```
>
> Både `fs` och `memory` som `message-store`-drivrutin gör att vissa IRCv3-funktioner inte fungerar som de ska (t.ex. IRCv3 `chathistory` med `memory` eller IRCv3 `reactions` med `fs`).

## Ansluta över WebSocket

Det går också att ansluta över WebSocket med IRCv3-tillägget för WebSocket. Om din soju exponerar WebSocket på `/socket` konfigurerar du Woggle så här:

```toml
[servers.<name>]
nickname = "<your-nickname>"
server = "<your-bouncer-url>"
port = 443
use_tls = true
use_websocket = true
websocket_path = "/socket"

[servers.<name>.sasl.plain]
username = "<your-username>"
password = "<your-password>"
```

## Automatisk identifiering av nätverk med tillägget `bouncer-networks`

För att ansluta med tillägget `bouncer-networks` kan du använda följande konfigurationsmall. Då ansluts du automatiskt till alla dina nätverk.

```toml
[servers.<name>]
nickname = "<your-nickname>"
server = "<your-bouncer-url>"

[servers.<name>.sasl.plain]
username = "<your-username>"
password = "<your-password>"
```

### Konfigurera enskilda nätverk

Lägg till en `networks`-sektion när ett nätverk behöver andra inställningar:

```toml
[servers.home]
nickname = "<your-nickname>"
server = "<your-bouncer-url>"

[servers.home.sasl.plain]
username = "<your-username>"
password = "<your-password>"

[servers.home.networks.libera.filters]
ignore = ["Guest9702"]
```

`home` är det lokalt konfigurerade servernamnet för bouncern, och `libera` är nätverksnamnet som det är angivet i soju.
Filtret gäller bara för det nätverket. Övriga inställningar som stöds hämtas
fortfarande från `[servers.home]`.

Se [`networks`](sv-Servers#networks) för alla inställningar som stöds.

Så här lägger du till ett nätverk i soju efter att du anslutit:

```sh
/msg BouncerServ net create -addr irc.libera.chat -name libera
```

Starta om Woggle om det nya nätverket inte dyker upp i sidopanelen.

## Manuell konfiguration per nätverk (äldre)

Vill du hellre ansluta manuellt till varje server kan du använda följande konfigurationsmall.

```toml
[servers.<name>]
nickname = "<your-nickname>"
server = "<your-bouncer-url>"
port = 6697

[servers.<name>.sasl.plain]
username = "<your-username>/<network>"
password = "<your-password>"
```

Här är ett exempel på en konfiguration för att ansluta till Libera:

```toml
[servers.libera]
nickname = "casperstorm"
server = "irc.your-bouncer-url.org"

[servers.libera.sasl.plain]
username = "casperstorm/irc.libera.chat"
password = "my-password"
```

## Använda chatthistorik

Du kan slå på oändlig rullning i historiken om du vill att äldre meddelanden ska laddas automatiskt.

```toml
[buffer.chathistory]
infinite_scroll = true
```
