# Proxy

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Proxy)

Proxyinställningar för Woggle.

> [!NOTE]
> Förfrågningar för [förhandsvisning](sv-Preview) går genom samma proxy som det aktuella meddelandet går genom (alltså om en proxy är inställd för en server går alla förhandsvisningar av meddelanden på den servern genom proxyn). Undantaget är [Tor](#tor)-proxyn: när Tor-proxyn används är förfrågningar för förhandsvisning avstängda.

## `http`

Inställningar för HTTP-proxy.

### `host`

Proxyvärd att ansluta till.

```toml
# Type: string
# Values: any string
# Default: not set

# Required

[proxy.http]
host = "192.168.1.100"
```

### `port`

Proxyport att ansluta på.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

# Required

[proxy.http]
port = 1080
```

### `username`

Användarnamn för proxyn.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.http]
username = "username"
```

### `password`

Lösenord för proxyn.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.http]
password = "password"
```

### `password_keyring`

Läs `password` från [systemets nyckelring](sv-Storing-Passwords-in-the-System-Keyring). Sätt värdet till `true` för att använda `proxy.http.password`. Sätt en sträng för att använda ett eget postnamn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

# Optional

[proxy.http]
password_keyring = true
```

## `socks5`

Inställningar för SOCKS5-proxy.

### `host`

Proxyvärd att ansluta till.

```toml
# Type: string
# Values: any string
# Default: not set

# Required

[proxy.socks5]
host = "192.168.1.100"
```

### `port`

Proxyport att ansluta på.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

# Required

[proxy.socks5]
port = 1080
```

### `username`

Användarnamn för proxyn.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.socks5]
username = "username"
```

### `password`

Lösenord för proxyn.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.socks5]
password = "password"
```

### `password_keyring`

Läs `password` från [systemets nyckelring](sv-Storing-Passwords-in-the-System-Keyring). Sätt värdet till `true` för att använda `proxy.socks5.password`. Sätt en sträng för att använda ett eget postnamn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

# Optional

[proxy.socks5]
password_keyring = true
```

## `tor`

Inställningar för Tor-proxy. Använder [Arti](https://arti.torproject.org/) för att bygga in Tor-stöd direkt i Woggle. Det kopplas inte in i en Tor-installation som redan finns. Vill du använda en befintlig Tor-daemon, använd [`[proxy.socks5]`](#socks5) i stället.

Det tar inte emot någon ytterligare konfiguration.

> [!WARNING]
> Tor-stöd ingår **inte som standard**. Du måste bygga Woggle med funktionen `tor` för att använda den här proxytypen. Se [Optional Features](sv-Optional-Features) för bygganvisningar.

> [!WARNING]
> För att skydda din integritet är [förhandsvisningar](sv-Preview) avstängda när Tor-proxyn används.

### Exempel

```toml
[proxy.tor]
```
