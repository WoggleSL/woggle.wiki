# CTCP

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-CTCP)

Inställningar för svar på [Client-to-Client Protocol](https://modern.ircdocs.horse/ctcp).

```toml
# Disable responses for TIME and VERSION responses

[ctcp]
time = false
version = false
```

## `ping`

Om Woggle ska svara på ett [CTCP PING](https://modern.ircdocs.horse/ctcp#ping)-meddelande.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
ping = true
```

## `source`

Om Woggle ska svara på ett [CTCP SOURCE](https://modern.ircdocs.horse/ctcp#source)-meddelande.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
source = true
```

## `time`

Om Woggle ska svara på ett [CTCP TIME](https://modern.ircdocs.horse/ctcp#time)-meddelande.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
time = true
```

## `version`

Om Woggle ska svara på ett [CTCP VERSION](https://modern.ircdocs.horse/ctcp#version)-meddelande.

```toml
# Type: boolean
# Values: true, false
# Default: true

[ctcp]
version = true
```

## `userinfo`

Om Woggle ska svara på ett [CTCP USERINFO](https://modern.ircdocs.horse/ctcp#userinfo)-meddelande. Svaret är aktiverat om det här alternativet är satt till en sträng, som då används som svar.

```toml
# Type: string
# Values: any string
# Default: not set

# Example usage: <nickname> (<realname>)
# KVIrc usage:   Age=<age>; Gender=<gender>; Location=<location>; Languages=<languages>; <other>

[ctcp]
userinfo = "<nickname> (<realname>)"
```
