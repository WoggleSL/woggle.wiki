# Flere servere

*Oversatt fra [engelsk](no-Multiple-Servers). Rediger gjerne på GitHub.*

Hvis du oppretter flere `[servers]`-seksjoner, kan du koble til flere servere.  
Alle innstillingene finner du i [serverseksjonen](no-Servers).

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
