# Flera servrar

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Multiple-Servers)

Genom att skapa flera `[servers]`-sektioner kan du ansluta till flera servrar.  
Alla konfigurationsalternativ finns i [konfigurationssektionen för servrar](sv-Servers).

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
