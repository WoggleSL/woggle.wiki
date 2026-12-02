# Flere servere

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Multiple-Servers)

Ved at oprette flere `[servers]`-afsnit kan du forbinde til flere servere.
Alle konfigurationsindstillinger findes i [afsnittet om serverkonfiguration](da-Servers).

```toml
[servers.Libera]
server = "irc.libera.chat"
use_tls = true # default value
port = 6697 # default value when use_tls = true

nickname = "nickname-on-libera"

channels = ["#woggle"]

[servers.OFTC]
server = "irc.oftc.net"
use_tls = true # default value
port = 6697 # default value when use_tls = true

nickname = "nickname-on-oftc"

[servers.2600net]
server = "irc.scuttled.net"
use_tls = true # default value
port = 6697 # default value when use_tls = true

nickname = "nickname-on-2600net"

channels = ["#2600"]
```
