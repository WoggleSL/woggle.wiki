# Platformspecifikt

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Platform-Specific)

Platformspecifikke indstillinger for Woggle.

- [Linux](#linux)
- [macOS](#macos)
- [Windows](#windows)

## `linux`

Linux-specifikke indstillinger

### `decorations`

Om vinduet skal have kant, titellinje osv. eller ej.

> [!WARNING]
> En genstart er påkrævet, før denne ændring træder i kraft.

```toml
# Type: boolean
# Values: true, false
# Default: true

[platform_specific]
linux.decorations = false
```

## `macos`

macOS-specifikke indstillinger

### `content_padding`

Styrer, om indholdet (ruderne) tegnes inde i titellinjens indholdsvisning eller får polstring lige under den.

```toml
# Type: string
# Values: "embedded-content", "padded-content"
# Default: "embedded-content"

[platform_specific]
macos.content_padding = "embedded-content"
```

### `sidebar_padding`

Styrer, om sidebaren tegnes inde i titellinjens indholdsvisning eller får polstring lige under den.

```toml
# Type: string
# Values: "embedded-content", "padded-content"
# Default: "padded-content"

[platform_specific]
macos.sidebar_padding = "embedded-content"
```

### `decorations`

Om vinduet skal have kant, trafiklys, titellinje osv. eller ej.

> [!WARNING]
> En genstart er påkrævet, før denne ændring træder i kraft.

```toml
# Type: boolean
# Values: true, false
# Default: true

[platform_specific]
macos.decorations = false
```

## `windows`

Windows-specifikke indstillinger

### `decorations`

Om vinduet skal have kant, titellinje osv. eller ej.

> [!WARNING]
> 💡 En genstart er påkrævet, før denne ændring træder i kraft.

```toml
# Type: boolean
# Values: true, false
# Default: true

[platform_specific]
windows.decorations = false
```
