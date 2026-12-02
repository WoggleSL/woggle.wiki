# Kontekstmeny

*Oversatt fra [engelsk](no-Context-Menu). Rediger gjerne på GitHub.*

Oppsett av kontekstmenyen

## `padding`

Juster avstanden (padding) i kontekstmenyen

### `entry`

Styrer avstanden rundt hver oppføring i kontekstmenyer.
Verdien er en liste der den første verdien er vertikal avstand og den andre er horisontal avstand. 

```toml
# Type: array
# Values: array
# Default: [4, 4]

[context_menu.padding]
entry = [2, 5]
```

## `show_user_metadata`

Styrer om brukermetadata vises i brukerens kontekstmeny når metadata er tilgjengelig.

```toml
# Type: boolean
# Values: true, false
# Default: true

[context_menu]
show_user_metadata = true
```
