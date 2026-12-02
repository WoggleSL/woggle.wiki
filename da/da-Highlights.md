# Highlights

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Highlights)

Highlights for hele programmet.

> [!TIP]
> Highlights-vinduet samler alle highlights ét sted.
> Det kan som standard åbnes via brugermenuen i sidebaren eller med genvejen <kbd>⌘</kbd> + <kbd>i</kbd> (macOS) / <kbd>ctrl</kbd> + <kbd>i</kbd> (andre).
> Se [Tastatur](da-Keyboard) for information om, hvordan genveje konfigureres.

## `match`

Highlight baseret på match

```toml
# Highlight on 'boat' and 'car' in any channel.
[[highlights.match]]
words = ["boat", "car"]
case_insensitive = true
sound = "bonk"

# Highlight when regex matches in any channel except #noisy-channel.
[[highlights.match]]
regex = '''(?i)\bcasper\b'''
exclude = ["#noisy-channel"]
```

### `words`

Du kan angive ord, der skal fremhæves, når de skrives.

Eksemplet viser ordmatch, som udløses ved `"word1"`, `"word2"` eller `"word3"` i en vilkårlig kanal.

```toml
# Type: array of strings
# Values: array of any strings
# Default: []

[[highlights.match]]
words = ["word1", "word2", "word3"]
```

### `case_insensitive`

Denne indstilling er kun tilgængelig, når `words` bruges som matchtype.
Du kan vælge, om der skal udløses uanset store/små bogstaver.

```toml
# Type: boolean
# Values: true, false
# Default: false

[[highlights.match]]
words = ["word1", "word2", "word3"]
case_insensitive = true
```

### `regex`

Match baseret på regulært udtryk.

> [!TIP]
> Brug toml-literal-strenge over flere linjer `'''\bfoo'd\b'''`, når du skriver et regulært udtryk. Det giver dig mulighed for at skrive udtrykket uden
> escaping. Du kan også bruge en literal streng `'\bfoo\b'`, men så kan du ikke bruge `'` inde i strengen.
> Uden literal-strenge skulle du skrive ovenstående som `"\\bfoo'd\\b"`

Eksemplet viser et regulært udtryk, der matcher ordet «casper», uanset store/små bogstaver og kun når det optræder som et helt ord i en vilkårlig kanal.

```toml
# Type: string
# Values: any string
# Default: not set

[[highlights.match]]
regex = '''(?i)\bcasper\b'''
```

### `name`

Valgfrit navn, der vises i highlight-notifikationen for dette match.

```toml
# Type: string
# Default: not set

[[highlights.match]]
name = "Someone said hi to alice or bob"
regex = '''Hi (alice|bob)'''
```

### `exclude`

[Eksklusionsbetingelser](da-Inclusion-Exclusion-Conditions), hvor du ikke bliver
fremhævet. Inklusionsbetingelser har forrang over eksklusionsbetingelser. Du kan
også udelukke alle betingelser ved at sætte den til `"all"` eller `"*"`.

Eksemplet viser et match med regulært udtryk, som udelukkes i `#noisy-channel`.

```toml
# Type: inclusion/exclusion conditions
# Values: user, channel, & server inclusion/exclusion conditions
# Default: not set

[[highlights.match]]
regex = '''(?i)\bcasper\b'''
exclude = { channels = ["#noisy-channel"] }
```

### `include`

[Inklusionsbetingelser](da-Inclusion-Exclusion-Conditions), hvor du bliver
fremhævet. Highlights er aktiveret under alle betingelser, medmindre de udtrykkeligt er
udelukket, så denne indstilling er kun relevant i kombination med indstillingen
`exclude`.

Eksemplet viser et ordmatch, som kun fremhæver i `#woggle`.

```toml
# Type: inclusion/exclusion conditions
# Values: user, channel, & server inclusion/exclusion conditions
# Default: not set

[[highlights.match]]
words = ["word1", "word2", "word3"]
exclude = "*"
include = { channels = ["#woggle"] }
```

### `sound`

Lyd, der afspilles ved notifikation om et highlight. Hvis den ikke er angivet, bruges den lyd,
der er angivet for highlight-notifikationer. Understøtter både indbyggede
lyde og eksterne lydfiler (`mp3`, `ogg`, `flac` eller `wav` placeret i
mappen `sounds` i [konfigurationsmappen](da-Configuration#mappe)). Se
[notifikationer](da-Notifications#sound) for en liste over alle indbyggede
lyde.

Når flere lyde er angivet, vælger Woggle tilfældigt én hver gang notifikationen udløses. Lyde fra alle matchende regler kombineres, med dubletter fjernet, også når dit nick fremhæves.

```toml
# Type: string or array of strings
# Values: `"<string>"`, `["<string>", "<string>"]` see above for built-in sounds, eg: "sing" or external sound.
# Default: not set

[[highlights.match]]
words = ["word1", "word2", "word3"]
sound = ["sing", "peck"]
```

## `nickname`

Nick-highlights

```toml
# Enable nickname highlights only in channel #woggle.
[highlights.nickname]
exclude = ["*"]
include = ["#woggle"]
```

### `exclude`

Kanaler, hvor du ikke bliver fremhævet.
Hvis du angiver `["#woggle"]`, bliver du ikke fremhævet i den kanal. Du kan også udelukke alle kanaler med et jokertegn: `["*"]`.

```toml
# Type: array of strings
# Values: array of any strings
# Default: []

[highlights.nickname]
exclude = ["*"]
```

### `include`

Kanaler, hvor du bliver fremhævet; kun nyttig sammen med `exclude = ["*"]`.
Hvis du angiver `["#woggle"]`, bliver du kun fremhævet i den kanal.

```toml
# Type: array of strings
# Values: array of any strings
# Default: ["*"]

[highlights.nickname]
exclude = ["*"]
include = ["#woggle"]
```

### `case_insensitive`

Om nick-highlightet skal udløses uanset store/små bogstaver.
Bruger den casemapping, der er [angivet af serveren](https://modern.ircdocs.horse/#casemapping-parameter).

```toml
# Type: boolean
# Values: true, false
# Default: true

[highlights.nickname]
case_insensitive = false
```
