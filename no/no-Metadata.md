# Metadata

*Oversatt fra [engelsk](no-Metadata). Rediger gjerne på GitHub.*

Innstillinger for IRCv3-metadata.

Metadatastøtte forutsetter at serveren annonserer funksjonen `draft/metadata-2`
(capability).

> [!NOTE]
> For å sette opp dine egne metadataverdier, se [`servers.<name>.metadata`](no-Servers#metadata).
>
> For å sette opp hvordan metadatanøklene vises, se [`display.nickname`](no-Display#nickname), [`display.nicklist_nickname`](no-Display#nicklist_nickname) og [`display.adapt_metadata_colors`](no-Display#adapt_metadata_colors).

## `preferred_keys`

Metadatanøkler du vil abonnere på, i prioritert rekkefølge.

```toml
# Type: array of strings
# Values: "display-name", "avatar", "pronouns", "homepage", "color", "status"
# Default: ["display-name", "avatar", "pronouns", "homepage", "color", "status"]

[metadata]
preferred_keys = ["display-name", "avatar", "pronouns", "homepage", "color", "status"]
```

## `avatar`

Avatarinnstillinger.

### `enabled`

Slå innlasting av avatarer på eller av.

```toml
# Type: boolean
# Values: true, false
# Default: true

[metadata.avatar]
enabled = true
```

### `size`

Bredde og høyde på avatarer i piksler.

```toml
# Type: integer
# Values: positive integers
# Default: 64

[metadata.avatar]
size = 64
```

### `exclude`

Utelat avatar-URL-er fra innlasting ved å oppgi regex-mønstre.

```toml
# Type: array of strings
# Values: array of regex patterns
# Default: []

[metadata.avatar]
exclude = []
```

Hindre at avatarer lastes for URL-er som treffer:

> [!TIP]
> Bruk TOMLs flerlinjede literale strenger `'''\bfoo'd\b'''` når du skriver et regex. Da slipper du å escape tegn. Du kan også bruke en literal streng `'\bfoo\b'`, men da kan du ikke bruke `'` inni strengen.
>
> Uten literale strenger måtte du skrevet det over som `"\\bfoo'd\\b"`

```toml
[metadata.avatar]
exclude = [
    '''https?://(www\.)?example\.com/.*''',
]
```
