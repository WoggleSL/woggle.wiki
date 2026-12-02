# Konfigurationseditor

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Config-Editor)

Indstillinger for konfigurationseditoren.

## `indent`

Tekst, der indsættes, når der trykkes på Tab i konfigurationseditoren. `"tab"` indsætter et tabulatortegn. Et positivt heltal fra 1 til 8 indsætter så mange mellemrum.

```toml
# Type: string or integer
# Values: "tab", or an integer from 1 to 8
# Default: "tab"

[config_editor]
indent = "tab"
```

Indsæt fire mellemrum:

```toml
[config_editor]
indent = 4
```
