# Metadata

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Metadata)

Indstillinger for IRCv3-metadata.

Understøttelse af metadata afhænger af, at serveren annoncerer capability'en `draft/metadata-2`.

> [!NOTE]
> Se [`servers.<name>.metadata`](da-Servers#metadata) for at konfigurere dine egne metadataværdier.
>
> Se [`display.nickname`](da-Display#nickname), [`display.nicklist_nickname`](da-Display#nicklist_nickname) og [`display.adapt_metadata_colors`](da-Display#adapt_metadata_colors) for at konfigurere, hvordan metadatanøglerne vises.

## `preferred_keys`

Metadatanøgler, der abonneres på, i prioriteret rækkefølge.

```toml
# Type: array of strings
# Values: "display-name", "avatar", "pronouns", "homepage", "color", "status"
# Default: ["display-name", "avatar", "pronouns", "homepage", "color", "status"]

[metadata]
preferred_keys = ["display-name", "avatar", "pronouns", "homepage", "color", "status"]
```

## `avatar`

Avatarindstillinger.

### `enabled`

Aktivér eller deaktivér indlæsning af avatarer.

```toml
# Type: boolean
# Values: true, false
# Default: true

[metadata.avatar]
enabled = true
```

### `size`

Avatarens bredde og højde i pixels.

```toml
# Type: integer
# Values: positive integers
# Default: 64

[metadata.avatar]
size = 64
```

### `exclude`

Udeluk avatar-URL'er fra at blive indlæst ved at angive regex-mønstre.

```toml
# Type: array of strings
# Values: array of regex patterns
# Default: []

[metadata.avatar]
exclude = []
```

Forhindr avatarer i at blive indlæst for matchende URL'er:

> [!TIP]
> Brug toml-literal-strenge over flere linjer `'''\bfoo'd\b'''`, når du skriver et regulært udtryk. Det giver dig mulighed for at skrive udtrykket uden escaping. Du kan også bruge en literal streng `'\bfoo\b'`, men så kan du ikke bruge `'` inde i strengen.
>
> Uden literal-strenge skulle du skrive ovenstående som `"\\bfoo'd\\b"`

```toml
[metadata.avatar]
exclude = [
    '''https?://(www\.)?example\.com/.*''',
]
```
