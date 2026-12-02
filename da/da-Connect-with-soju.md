# Forbind med soju

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Connect-with-soju)

Woggle understøtter to forskellige måder at forbinde til en [**soju**](https://soju.im/)-bouncer på

1. Automatisk netværksgenkendelse med udvidelsen [`bouncer-networks`](https://codeberg.org/emersion/soju/src/branch/master/doc/ext/bouncer-networks.md)
2. Manuel konfiguration pr. netværk (ældre metode)

> [!TIP]
> Det anbefales kraftigt at [konfigurere](https://soju.im/doc/soju.1.html#CONFIG_FILE) soju med `message-store`-driveren `db` med:
> ```
> message-store db
> ```
>
> Både `fs`- og `memory`-driverne til `message-store` er uforenelige med, at nogle IRCv3-funktioner virker korrekt (f.eks. IRCv3 `chathistory` med `memory`-driveren eller IRCv3 `reactions` med `fs`-driveren).

## Forbind over WebSocket

Det er også muligt at forbinde over WebSocket med IRCv3 WebSocket-udvidelsen. For en soju, der eksponerer WebSocket på `/socket`, konfigurér Woggle sådan her:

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

## Automatisk netværksgenkendelse med udvidelsen `bouncer-networks`

For at forbinde med udvidelsen `bouncer-networks` kan du bruge følgende konfigurationsskabelon. Det sørger for, at du automatisk forbindes til alle dine netværk.

```toml
[servers.<name>]
nickname = "<your-nickname>"
server = "<your-bouncer-url>"

[servers.<name>.sasl.plain]
username = "<your-username>"
password = "<your-password>"
```

### Konfigurér enkelte netværk

Tilføj et `networks`-afsnit, når ét netværk skal have andre indstillinger:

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

`home` er det lokalt konfigurerede servernavn for bouncen, og `libera` er netværksnavnet, som det er angivet i soju.
Filteret gælder kun for det netværk. Andre understøttede indstillinger
kommer stadig fra `[servers.home]`.

Se [`networks`](da-Servers#networks) for alle understøttede
indstillinger.

Sådan tilføjer du et netværk til soju, efter du har forbundet:

```sh
/msg BouncerServ net create -addr irc.libera.chat -name libera
```

Genstart Woggle, hvis det nye netværk ikke vises i sidebaren.

## Manuel konfiguration pr. netværk (ældre metode)

Hvis du hellere vil forbinde manuelt til hver server, kan du bruge følgende konfigurationsskabelon.

```toml
[servers.<name>]
nickname = "<your-nickname>"
server = "<your-bouncer-url>"
port = 6697

[servers.<name>.sasl.plain]
username = "<your-username>/<network>"
password = "<your-password>"
```

Her er et eksempel på en konfiguration til at forbinde til Libera:

```toml
[servers.libera]
nickname = "casperstorm"
server = "irc.your-bouncer-url.org"

[servers.libera.sasl.plain]
username = "casperstorm/irc.libera.chat"
password = "my-password"
```

## Brug af chathistorik

Du kan aktivere uendelig rulning i historikken, hvis du automatisk vil indlæse ældre beskeder.

```toml
[buffer.chathistory]
infinite_scroll = true
```
