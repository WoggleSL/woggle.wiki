# Plattformsspecifikt

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Platform-Specific)

Plattformsspecifika inställningar för Woggle.

- [Linux](#linux)
- [macOS](#macos)
- [Windows](#windows)

## `linux`

Inställningar för Linux

### `decorations`

Om fönstret ska ha ram, titelrad och så vidare eller inte.

> [!WARNING]
> Ändringen kräver omstart för att gälla.

```toml
# Type: boolean
# Values: true, false
# Default: true

[platform_specific]
linux.decorations = false
```

## `macos`

Inställningar för macOS

### `content_padding`

Styr om innehållet (rutorna) ritas inuti titelradens innehållsvy eller läggs med utfyllnad precis under den.

```toml
# Type: string
# Values: "embedded-content", "padded-content"
# Default: "embedded-content"

[platform_specific]
macos.content_padding = "embedded-content"
```

### `sidebar_padding`

Styr om sidopanelen ritas inuti titelradens innehållsvy eller läggs med utfyllnad precis under den.

```toml
# Type: string
# Values: "embedded-content", "padded-content"
# Default: "padded-content"

[platform_specific]
macos.sidebar_padding = "embedded-content"
```

### `decorations`

Om fönstret ska ha ram, fönsterknappar (trafikljus), titelrad och så vidare eller inte.

> [!WARNING]
> Ändringen kräver omstart för att gälla.

```toml
# Type: boolean
# Values: true, false
# Default: true

[platform_specific]
macos.decorations = false
```

## `windows`

Inställningar för Windows

### `decorations`

Om fönstret ska ha ram, titelrad och så vidare eller inte.

> [!WARNING]
> 💡 Ändringen kräver omstart för att gälla.

```toml
# Type: boolean
# Values: true, false
# Default: true

[platform_specific]
windows.decorations = false
```
