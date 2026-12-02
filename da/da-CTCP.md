# CTCP

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-CTCP)

Indstillinger for svar i [Client-to-Client Protocol](https://modern.ircdocs.horse/ctcp).

```toml
# Disable responses for TIME and VERSION responses

[ctcp]
time = false
version = false
```

## `ping`

Om Woggle svarer på en [CTCP PING](https://modern.ircdocs.horse/ctcp#ping)-besked.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
ping = true
```

## `source`

Om Woggle svarer på en [CTCP SOURCE](https://modern.ircdocs.horse/ctcp#source)-besked.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
source = true
```

## `time`

Om Woggle svarer på en [CTCP TIME](https://modern.ircdocs.horse/ctcp#time)-besked.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
time = true
```

## `version`

Om Woggle svarer på en [CTCP VERSION](https://modern.ircdocs.horse/ctcp#version)-besked.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
version = true
```

## `userinfo`

Om Woggle svarer på en [CTCP USERINFO](https://modern.ircdocs.horse/ctcp#userinfo)-besked. Svaret er aktiveret, hvis denne indstilling er sat til en streng, som bruges som svar.

```toml
# Type: string
# Values: any string
# Default: not set

# Example usage: <nickname> (<realname>)
# KVIrc usage:   Age=<age>; Gender=<gender>; Location=<location>; Languages=<languages>; <other>

[ctcp]
userinfo = "<nickname> (<realname>)"
```
