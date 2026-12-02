# Koble til med soju

*Oversatt fra [engelsk](no-Connect-with-soju). Rediger gjerne på GitHub.*

Woggle støtter to måter å koble til en [**soju**](https://soju.im/)-bouncer på

1. Automatisk nettverksgjenkjenning med utvidelsen [`bouncer-networks`](https://codeberg.org/emersion/soju/src/branch/master/doc/ext/bouncer-networks.md)
2. Manuelt oppsett per nettverk (eldre måte)

> [!TIP]
> Det anbefales sterkt å [sette opp](https://soju.im/doc/soju.1.html#CONFIG_FILE) soju med `message-store`-driveren `db`:
> ```
> message-store db
> ```
>
> Både `fs`- og `memory`-driveren for `message-store` er uforenlige med at enkelte IRCv3-funksjoner fungerer riktig (f.eks. IRCv3 `chathistory` med `memory`-driveren eller IRCv3 `reactions` med `fs`-driveren).

## Koble til over WebSocket

Det er også mulig å koble til over WebSocket med IRCv3-utvidelsen for WebSocket. For en soju som tilbyr WebSocket på `/socket`, setter du opp Woggle slik:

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

## Automatisk nettverksgjenkjenning med utvidelsen `bouncer-networks`

For å koble til med utvidelsen `bouncer-networks` kan du bruke malen under. Da blir du automatisk koblet til alle nettverkene dine.

```toml
[servers.<name>]
nickname = "<your-nickname>"
server = "<your-bouncer-url>"

[servers.<name>.sasl.plain]
username = "<your-username>"
password = "<your-password>"
```

### Sett opp enkeltnettverk

Legg til en `networks`-seksjon når ett nettverk trenger andre innstillinger:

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

`home` er det lokalt oppsatte servernavnet på bouncerne, og `libera` er nettverksnavnet slik det er angitt i soju.
Filteret gjelder bare det nettverket. Andre støttede innstillinger kommer fortsatt
fra `[servers.home]`.

Se [`networks`](no-Servers#networks) for alle støttede
innstillinger.

For å legge til et nettverk i soju etter at du har koblet til:

```sh
/msg BouncerServ net create -addr irc.libera.chat -name libera
```

Start Woggle på nytt hvis det nye nettverket ikke dukker opp i sidefeltet.

## Manuelt oppsett per nettverk (eldre måte)

Hvis du heller vil koble til hver server manuelt, kan du bruke malen under.

```toml
[servers.<name>]
nickname = "<your-nickname>"
server = "<your-bouncer-url>"
port = 6697

[servers.<name>.sasl.plain]
username = "<your-username>/<network>"
password = "<your-password>"
```

Her er et eksempel på oppsett for å koble til Libera:

```toml
[servers.libera]
nickname = "casperstorm"
server = "irc.your-bouncer-url.org"

[servers.libera.sasl.plain]
username = "casperstorm/irc.libera.chat"
password = "my-password"
```

## Bruke chathistorikk

Du kan slå på uendelig rulling i historikken hvis du vil laste eldre meldinger automatisk.

```toml
[buffer.chathistory]
infinite_scroll = true
```
