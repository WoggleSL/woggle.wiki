# Kontekstmenu

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Context-Menu)

Konfiguration af kontekstmenuen

## `padding`

Justér polstringen i kontekstmenuen

### `entry`

Styrer polstringen omkring hver post i kontekstmenuer.
Værdien er en liste, hvor den første værdi er lodret polstring og den anden er vandret polstring.

```toml
# Type: array
# Values: array
# Default: [4, 4]

[context_menu.padding]
entry = [2, 5]
```

## `show_user_metadata`

Styr, om brugermetadata vises i brugerens kontekstmenuer, når metadata er tilgængelige.

```toml
# Type: boolean
# Values: true, false
# Default: true

[context_menu]
show_user_metadata = true
```
