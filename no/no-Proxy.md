# Proxy

*Oversatt fra [engelsk](no-Proxy). Rediger gjerne på GitHub.*

Proxy-innstillinger for Woggle.

> [!NOTE]
> Forespørsler for [forhåndsvisning](no-Preview) går gjennom den samme proxyen som den tilhørende meldingen går gjennom (altså: hvis det er satt opp en proxy for en server, går alle forhåndsvisninger for meldinger på den serveren gjennom proxyen). Unntaket er [Tor](#tor)-proxyen. Når Tor-proxyen brukes, er forespørsler om forhåndsvisning slått av.

## `http`

Innstillinger for HTTP-proxy.

### `host`

Proxy-verten det skal kobles til.

```toml
# Type: string
# Values: any string
# Default: not set

# Required

[proxy.http]
host = "192.168.1.100"
```

### `port`

Proxy-porten det skal kobles til.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

# Required

[proxy.http]
port = 1080
```

### `username`

Brukernavn for proxyen.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.http]
username = "username"
```

### `password`

Passord for proxyen.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.http]
password = "password"
```

### `password_keyring`

Les `password` fra [systemets nøkkelring](no-Storing-Passwords-in-the-System-Keyring). Sett denne til `true` for å bruke `proxy.http.password`. Sett en streng for å bruke et eget oppføringsnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

# Optional

[proxy.http]
password_keyring = true
```

## `socks5`

Innstillinger for Socks5-proxy.

### `host`

Proxy-verten det skal kobles til.

```toml
# Type: string
# Values: any string
# Default: not set

# Required

[proxy.socks5]
host = "192.168.1.100"
```

### `port`

Proxy-porten det skal kobles til.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

# Required

[proxy.socks5]
port = 1080
```

### `username`

Brukernavn for proxyen.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.socks5]
username = "username"
```

### `password`

Passord for proxyen.

```toml
# Type: string
# Values: any string
# Default: not set

# Optional

[proxy.socks5]
password = "password"
```

### `password_keyring`

Les `password` fra [systemets nøkkelring](no-Storing-Passwords-in-the-System-Keyring). Sett denne til `true` for å bruke `proxy.socks5.password`. Sett en streng for å bruke et eget oppføringsnavn.

```toml
# Type: boolean or string
# Values: true, false, or any non-empty string
# Default: false

# Optional

[proxy.socks5]
password_keyring = true
```

## `tor`

Innstillinger for Tor-proxy. Bruker [Arti](https://arti.torproject.org/) til å bygge Tor-støtte rett inn i Woggle. Kobles ikke til et eksisterende Tor-oppsett. Hvis du vil bruke en Tor-daemon du allerede har, bruker du [`[proxy.socks5]`](#socks5) i stedet.

Den tar ikke imot flere innstillinger.

> [!WARNING]
> Tor-støtte er **ikke med som standard**. Du må bygge Woggle med funksjonen `tor` for å bruke denne proxytypen. Se [Valgfrie funksjoner](no-Optional-Features) for hvordan du bygger.

> [!WARNING]
> For å ta vare på personvernet er [forhåndsvisninger](no-Preview) slått av når Tor-proxyen brukes.

### Eksempel

```toml
[proxy.tor]
```
