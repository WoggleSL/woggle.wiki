# Konfigurasjonsredigerer

*Oversatt fra [engelsk](no-Config-Editor). Rediger gjerne på GitHub.*

Innstillinger for konfigurasjonsredigereren.

## `indent`

Tekst som settes inn når du trykker Tab i konfigurasjonsredigereren. `"tab"` setter inn et tabulatortegn. Et positivt heltall fra 1 til 8 setter inn like mange mellomrom.

```toml
# Type: string or integer
# Values: "tab", or an integer from 1 to 8
# Default: "tab"

[config_editor]
indent = "tab"
```

Sett inn fire mellomrom:

```toml
[config_editor]
indent = 4
```
