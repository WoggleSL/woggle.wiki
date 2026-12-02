# CTCP

*Oversatt fra [engelsk](no-CTCP). Rediger gjerne på GitHub.*

Innstillinger for svar i [Client-to-Client Protocol](https://modern.ircdocs.horse/ctcp).

```toml
# Disable responses for TIME and VERSION responses

[ctcp]
time = false
version = false
```

## `ping`

Om Woggle svarer på en [CTCP PING](https://modern.ircdocs.horse/ctcp#ping)-melding.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
ping = true
```

## `source`

Om Woggle svarer på en [CTCP SOURCE](https://modern.ircdocs.horse/ctcp#source)-melding.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
source = true
```

## `time`

Om Woggle svarer på en [CTCP TIME](https://modern.ircdocs.horse/ctcp#time)-melding.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
time = true
```

## `version`

Om Woggle svarer på en [CTCP VERSION](https://modern.ircdocs.horse/ctcp#version)-melding.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
version = true
```

## `userinfo`

Om Woggle svarer på en [CTCP USERINFO](https://modern.ircdocs.horse/ctcp#userinfo)-melding. Svaret er slått på hvis denne innstillingen er satt til en streng, som da brukes som svar.

```toml
# Type: string
# Values: any string
# Default: not set

# Example usage: <nickname> (<realname>)
# KVIrc usage:   Age=<age>; Gender=<gender>; Location=<location>; Languages=<languages>; <other>

[ctcp]
userinfo = "<nickname> (<realname>)"
```
