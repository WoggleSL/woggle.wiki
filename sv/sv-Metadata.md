# Metadata

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Metadata)

Inställningar för IRCv3-metadata.

Stöd för metadata kräver att servern annonserar förmågan `draft/metadata-2`.

> [!NOTE]
> Hur du ställer in dina egna metadatavärden står under [`servers.<name>.metadata`](sv-Servers#metadata).
>
> Hur metadatanycklarna visas ställer du in med [`display.nickname`](sv-Display#nickname), [`display.nicklist_nickname`](sv-Display#nicklist_nickname) och [`display.adapt_metadata_colors`](sv-Display#adapt_metadata_colors).

## `preferred_keys`

Metadatanycklar att prenumerera på, i prioritetsordning.

```toml
# Type: array of strings
# Values: "display-name", "avatar", "pronouns", "homepage", "color", "status"
# Default: ["display-name", "avatar", "pronouns", "homepage", "color", "status"]

[metadata]
preferred_keys = ["display-name", "avatar", "pronouns", "homepage", "color", "status"]
```

## `avatar`

Avatarinställningar.

### `enabled`

Slå på eller av inläsning av avatarer.

```toml
# Type: boolean
# Values: true, false
# Default: true

[metadata.avatar]
enabled = true
```

### `size`

Avatarens bredd och höjd i pixlar.

```toml
# Type: integer
# Values: positive integers
# Default: 64

[metadata.avatar]
size = 64
```

### `exclude`

Utesluta avatar-URL:er från inläsning med reguljära uttryck.

```toml
# Type: array of strings
# Values: array of regex patterns
# Default: []

[metadata.avatar]
exclude = []
```

Hindra att avatarer läses in för matchande URL:er:

> [!TIP]
> Använd flerradiga literala toml-strängar `'''\bfoo'd\b'''` när du skriver ett reguljärt uttryck. Då slipper du skriva escape-tecken. Du kan också använda en literal sträng `'\bfoo\b'`, men då kan du inte ha `'` inuti strängen.
>
> Utan literala strängar hade du behövt skriva ovanstående som `"\\bfoo'd\\b"`

```toml
[metadata.avatar]
exclude = [
    '''https?://(www\.)?example\.com/.*''',
]
```
