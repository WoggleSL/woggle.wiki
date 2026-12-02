# Plattformspesifikt

*Oversatt fra [engelsk](no-Platform-Specific). Rediger gjerne på GitHub.*

Plattformspesifikke innstillinger for Woggle.

- [Linux](#linux)
- [macOS](#macos)
- [Windows](#windows)

## `linux`

Innstillinger for Linux

### `decorations`

Om vinduet skal ha ramme, tittellinje osv. eller ikke.

> [!WARNING]
> Programmet må startes på nytt for at endringen skal tre i kraft.

```toml
# Type: boolean
# Values: true, false
# Default: true

[platform_specific]
linux.decorations = false
```

## `macos`

Innstillinger for macOS

### `content_padding`

Styrer om innholdet (panes) tegnes inni tittellinjens innholdsvisning, eller med avstand rett under den.

```toml
# Type: string
# Values: "embedded-content", "padded-content"
# Default: "embedded-content"

[platform_specific]
macos.content_padding = "embedded-content"
```

### `sidebar_padding`

Styrer om sidefeltet tegnes inni tittellinjens innholdsvisning, eller med avstand rett under den.

```toml
# Type: string
# Values: "embedded-content", "padded-content"
# Default: "padded-content"

[platform_specific]
macos.sidebar_padding = "embedded-content"
```

### `decorations`

Om vinduet skal ha ramme, trafikklys-knapper, tittellinje osv. eller ikke.

> [!WARNING]
> Programmet må startes på nytt for at endringen skal tre i kraft.

```toml
# Type: boolean
# Values: true, false
# Default: true

[platform_specific]
macos.decorations = false
```

## `windows`

Innstillinger for Windows

### `decorations`

Om vinduet skal ha ramme, tittellinje osv. eller ikke.

> [!WARNING]
> 💡 Programmet må startes på nytt for at endringen skal tre i kraft.

```toml
# Type: boolean
# Values: true, false
# Default: true

[platform_specific]
windows.decorations = false
```
