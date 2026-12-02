# Highlights

*Oversatt fra [engelsk](no-Highlights). Rediger gjerne på GitHub.*

Highlights for hele programmet.

> [!TIP]
> Highlights-vinduet samler alle highlights på ett sted.
> Det kan åpnes fra brukermenyen i sidefeltet eller med hurtigtasten <kbd>⌘</kbd> + <kbd>i</kbd> (macOS) / <kbd>ctrl</kbd> + <kbd>i</kbd> (andre) som standard.
> Se [Tastatur](no-Keyboard) for hvordan du setter opp hurtigtaster.

## `match`

Highlight basert på treff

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

Du kan angi ord som skal utheves når de skrives.

Eksempelet viser ordtreff, som utløses på `"word1"`, `"word2"` eller `"word3"` i en hvilken som helst kanal.

```toml
# Type: array of strings
# Values: array of any strings
# Default: []

[[highlights.match]]
words = ["word1", "word2", "word3"]
```

### `case_insensitive`

Dette valget er bare tilgjengelig når `words` brukes som trefftype.
Du kan velge om det skal utløses uavhengig av store og små bokstaver.

```toml
# Type: boolean
# Values: true, false
# Default: false

[[highlights.match]]
words = ["word1", "word2", "word3"]
case_insensitive = true
```

### `regex`

Treff basert på regex.

> [!TIP]
> Bruk TOMLs flerlinjede literale strenger `'''\bfoo'd\b'''` når du skriver et regex. Da slipper du å
> escape tegn. Du kan også bruke en literal streng `'\bfoo\b'`, men da kan du ikke bruke `'` inni strengen.
> Uten literale strenger måtte du skrevet det over som `"\\bfoo'd\\b"`

Eksempelet viser et regex som treffer ordet «casper», uavhengig av store og små bokstaver og bare når det står som et helt ord, i en hvilken som helst kanal.

```toml
# Type: string
# Values: any string
# Default: not set

[[highlights.match]]
regex = '''(?i)\bcasper\b'''
```

### `name`

Valgfritt navn som vises i highlight-varselet for dette treffet.

```toml
# Type: string
# Default: not set

[[highlights.match]]
name = "Someone said hi to alice or bob"
regex = '''Hi (alice|bob)'''
```

### `exclude`

[Ekskluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der du ikke skal
utheves. Inkluderingsbetingelser har forrang over ekskluderingsbetingelser. Du kan også ekskludere alle betingelser ved å sette verdien til `"all"` eller `"*"`.

Eksempelet viser et regex-treff som ekskluderes i `#noisy-channel`.

```toml
# Type: inclusion/exclusion conditions
# Values: user, channel, & server inclusion/exclusion conditions
# Default: not set

[[highlights.match]]
regex = '''(?i)\bcasper\b'''
exclude = { channels = ["#noisy-channel"] }
```

### `include`

[Inkluderingsbetingelser](no-Inclusion-Exclusion-Conditions) der du skal
utheves. Highlights er slått på under alle betingelser med mindre de er eksplisitt
ekskludert, så denne innstillingen er bare relevant sammen med innstillingen
`exclude`.

Eksempelet viser et ordtreff som bare utheves i `#woggle`.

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

Lyden som spilles når du varsles om en highlight. Hvis den ikke er angitt, brukes lyden
som er angitt for highlight-varsler. Støtter både innebygde
lyder og eksterne lydfiler (`mp3`, `ogg`, `flac` eller `wav` lagt i
mappen `sounds` i [konfigurasjonsmappen](no-Configuration#mappe)). Se
[varsler](no-Notifications#sound) for en liste over alle innebygde
lyder.

Når flere lyder er angitt, velger Woggle en tilfeldig hver gang varselet utløses. Lyder fra alle regler som treffer, slås sammen og duplikater fjernes, også når nicken din utheves.

```toml
# Type: string or array of strings
# Values: `"<string>"`, `["<string>", "<string>"]` see above for built-in sounds, eg: "sing" or external sound.
# Default: not set

[[highlights.match]]
words = ["word1", "word2", "word3"]
sound = ["sing", "peck"]
```

## `nickname`

Highlights på nick

```toml
# Enable nickname highlights only in channel #woggle.
[highlights.nickname]
exclude = ["*"]
include = ["#woggle"]
```

### `exclude`

Kanaler der du ikke skal utheves.
Hvis du angir `["#woggle"]`, utheves du ikke i den kanalen. Du kan også ekskludere alle kanaler med jokertegn: `["*"]`.

```toml
# Type: array of strings
# Values: array of any strings
# Default: []

[highlights.nickname]
exclude = ["*"]
```

### `include`

Kanaler der du skal utheves. Bare nyttig sammen med `exclude = ["*"]`.
Hvis du angir `["#woggle"]`, utheves du bare i den kanalen.

```toml
# Type: array of strings
# Values: array of any strings
# Default: ["*"]

[highlights.nickname]
exclude = ["*"]
include = ["#woggle"]
```

### `case_insensitive`

Om nick-highlight skal utløses uavhengig av store og små bokstaver.
Bruker casemapping [slik serveren angir](https://modern.ircdocs.horse/#casemapping-parameter).

```toml
# Type: boolean
# Values: true, false
# Default: true

[highlights.nickname]
case_insensitive = false
```
