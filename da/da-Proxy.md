# Proxy

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Proxy)

Proxyindstillinger for Woggle.

> [!NOTE]
> Anmodninger om [forhåndsvisning](da-Preview) sendes gennem den samme proxy som den tilhørende besked (dvs. hvis der er konfigureret en proxy for en server, sendes alle forhåndsvisninger af beskeder på den server gennem proxyen).  Undtagen for [Tor](#tor)-proxyen;  når Tor-proxyen bruges, er forhåndsvisningsanmodninger deaktiveret.

## `http`

HTTP-proxyindstillinger.

### `host`

Proxyværten, der skal forbindes til.

```toml
# Type: string
# Values: any string
# Default: not set

# Required

[proxy.http]
host = "192.168.1.100"
```

### `port`

Proxyporten, der skal forbindes på.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

# Required

[proxy.http]
port = 1080
```

### `username`

Proxybrugernavn.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.http]
username = "username"
```

### `password`

Proxyadgangskode.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.http]
password = "password"
```

### `password_keyring`

Læs `password` fra [systemets nøglering](da-Storing-Passwords-in-the-System-Keyring). Sæt den til `true` for at bruge `proxy.http.password`. Angiv en streng for at bruge et eget postnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

# Optional

[proxy.http]
password_keyring = true
```

## `socks5`

SOCKS5-proxyindstillinger.

### `host`

Proxyværten, der skal forbindes til.

```toml
# Type: string
# Values: any string
# Default: not set

# Required

[proxy.socks5]
host = "192.168.1.100"
```

### `port`

Proxyporten, der skal forbindes på.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

# Required

[proxy.socks5]
port = 1080
```

### `username`

Proxybrugernavn.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.socks5]
username = "username"
```

### `password`

Proxyadgangskode.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.socks5]
password = "password"
```

### `password_keyring`

Læs `password` fra [systemets nøglering](da-Storing-Passwords-in-the-System-Keyring). Sæt den til `true` for at bruge `proxy.socks5.password`. Angiv en streng for at bruge et eget postnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

# Optional

[proxy.socks5]
password_keyring = true
```

## `tor`

Tor-proxyindstillinger. Bruger [Arti](https://arti.torproject.org/) til at integrere Tor-understøttelse direkte i Woggle. Integrerer ikke med en eksisterende Tor-opsætning.  Brug i stedet [`[proxy.socks5]`](#socks5) for at bruge en eksisterende Tor-dæmon.

Den accepterer ingen yderligere konfiguration.

> [!WARNING]
> Tor-understøttelse er **ikke med som standard**. Du skal bygge Woggle med funktionen `tor` for at bruge denne proxytype. Se [Valgfrie funktioner](da-Optional-Features) for byggeanvisninger.

> [!WARNING]
> For at beskytte privatlivet er [forhåndsvisninger](da-Preview) deaktiveret, når Tor-proxyen bruges.

### Eksempel

```toml
[proxy.tor]
```
