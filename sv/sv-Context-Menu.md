# Snabbmeny

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Context-Menu)

Konfiguration av snabbmenyn

## `padding`

Justera utfyllnaden (padding) i snabbmenyn

### `entry`

Styr utfyllnaden runt varje post i snabbmenyer.
Värdet är en lista där det första värdet är vertikal utfyllnad och det andra horisontell utfyllnad. 

```toml
# Type: array
# Values: array
# Default: [4, 4]

[context_menu.padding]
entry = [2, 5]
```

## `show_user_metadata`

Styr om användarmetadata visas i användarnas snabbmenyer när metadata finns.

```toml
# Type: boolean
# Values: true, false
# Default: true

[context_menu]
show_user_metadata = true
```
