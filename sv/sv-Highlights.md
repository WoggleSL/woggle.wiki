# Highlights

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Highlights)

Highlights som gäller i hela programmet.

> [!TIP]
> Highlights-fönstret samlar alla highlights på ett ställe.
> Du når det via användarmenyn i sidopanelen eller med kortkommandot <kbd>⌘</kbd> + <kbd>i</kbd> (macOS) / <kbd>ctrl</kbd> + <kbd>i</kbd> (övriga) som standard.
> Se [Keyboard](sv-Keyboard) för hur du ställer in kortkommandon.

## `match`

Highlighta utifrån matchningar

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

Du kan ange ord som ska highlightas när de skrivs.

Exemplet visar ordmatchningar som utlöses av `"word1"`, `"word2"` eller `"word3"` i valfri kanal.

```toml
# Type: array of strings
# Values: array of any strings
# Default: []

[[highlights.match]]
words = ["word1", "word2", "word3"]
```

### `case_insensitive`

Det här alternativet finns bara när du använder `words` som matchningstyp.
Du kan välja om det ska utlösas oavsett skiftläge.

```toml
# Type: boolean
# Values: true, false
# Default: false

[[highlights.match]]
words = ["word1", "word2", "word3"]
case_insensitive = true
```

### `regex`

Matcha med reguljärt uttryck.

> [!TIP]
> Använd flerradiga literala toml-strängar `'''\bfoo'd\b'''` när du skriver ett reguljärt uttryck. Då slipper du
> skriva escape-tecken. Du kan också använda en literal sträng `'\bfoo\b'`, men då kan du inte ha `'` inuti strängen.
> Utan literala strängar hade du behövt skriva ovanstående som `"\\bfoo'd\\b"`

Exemplet visar ett reguljärt uttryck som matchar ordet "casper", oavsett skiftläge och bara när det står som ett helt ord, i valfri kanal.

```toml
# Type: string
# Values: any string
# Default: not set

[[highlights.match]]
regex = '''(?i)\bcasper\b'''
```

### `name`

Valfritt namn som visas i highlightnotisen för den här matchningen.

```toml
# Type: string
# Default: not set

[[highlights.match]]
name = "Someone said hi to alice or bob"
regex = '''Hi (alice|bob)'''
```

### `exclude`

[Uteslutningsvillkor](sv-Inclusion-Exclusion-Conditions) där du inte ska
highlightas. Inkluderingsvillkor går före uteslutningsvillkor. Du kan också
utesluta alla villkor genom att sätta värdet till `"all"` eller `"*"`.

Exemplet visar en regex-matchning som utesluts i `#noisy-channel`.

```toml
# Type: inclusion/exclusion conditions
# Values: user, channel, & server inclusion/exclusion conditions
# Default: not set

[[highlights.match]]
regex = '''(?i)\bcasper\b'''
exclude = { channels = ["#noisy-channel"] }
```

### `include`

[Inkluderingsvillkor](sv-Inclusion-Exclusion-Conditions) där du ska
highlightas. Highlights är på i alla villkor om de inte uttryckligen
utesluts, så den här inställningen spelar bara roll tillsammans med
inställningen `exclude`.

Exemplet visar en ordmatchning som bara highlightar i `#woggle`.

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

Ljud som spelas när en highlight meddelas. Om det inte anges används ljudet
som är inställt för highlightnotiser. Stöder både inbyggda
ljud och externa ljudfiler (`mp3`, `ogg`, `flac` eller `wav` som läggs i mappen
`sounds` i [konfigurationsmappen](sv-Configuration#mapp)). Se
[notifications](sv-Notifications#sound) för en lista över alla inbyggda
ljud.

När flera ljud anges väljer Woggle ett slumpmässigt varje gång notisen utlöses. Ljud från alla matchande regler slås ihop, dubbletter tas bort, även när ditt nick highlightas.

```toml
# Type: string or array of strings
# Values: `"<string>"`, `["<string>", "<string>"]` see above for built-in sounds, eg: "sing" or external sound.
# Default: not set

[[highlights.match]]
words = ["word1", "word2", "word3"]
sound = ["sing", "peck"]
```

## `nickname`

Highlights för nick

```toml
# Enable nickname highlights only in channel #woggle.
[highlights.nickname]
exclude = ["*"]
include = ["#woggle"]
```

### `exclude`

Kanaler där du inte ska highlightas.
Om du anger `["#woggle"]` highlightas du inte i den kanalen. Du kan också utesluta alla kanaler med ett jokertecken: `["*"]`.

```toml
# Type: array of strings
# Values: array of any strings
# Default: []

[highlights.nickname]
exclude = ["*"]
```

### `include`

Kanaler där du ska highlightas, används bara tillsammans med `exclude = ["*"]`.
Om du anger `["#woggle"]` highlightas du bara i den kanalen.

```toml
# Type: array of strings
# Values: array of any strings
# Default: ["*"]

[highlights.nickname]
exclude = ["*"]
include = ["#woggle"]
```

### `case_insensitive`

Om highlight för nick ska utlösas oavsett skiftläge.
Använder den teckentabell (casemapping) som [servern anger](https://modern.ircdocs.horse/#casemapping-parameter).

```toml
# Type: boolean
# Values: true, false
# Default: true

[highlights.nickname]
case_insensitive = false
```
