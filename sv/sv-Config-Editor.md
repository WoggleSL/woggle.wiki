# Konfigurationseditor

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Config-Editor)

Inställningar för konfigurationseditorn.

## `indent`

Text som infogas när du trycker på Tab i konfigurationseditorn. `"tab"` infogar ett tabbtecken. Ett positivt heltal från 1 till 8 infogar så många mellanslag.

```toml
# Type: string or integer
# Values: "tab", or an integer from 1 to 8
# Default: "tab"

[config_editor]
indent = "tab"
```

Infoga fyra mellanslag:

```toml
[config_editor]
indent = 4
```
