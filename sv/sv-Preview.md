# Förhandsvisning

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Preview)

Inställningar för förhandsvisning av URL:er i Woggle.

## `enabled`

Slå på eller av förhandsvisningar globalt med ett booleskt värde, eller slå bara på dem för URL:er som matchar vissa reguljära uttryck.

```toml
# Type: boolean or array of strings
# Values: true, false, or array of regex patterns
# Default: true

[preview]
enabled = true
```

Visa bara förhandsvisningar för matchande URL:er:

> [!TIP]
> Använd flerradiga literala toml-strängar `'''\bfoo'd\b'''` när du skriver ett reguljärt uttryck. Då slipper du skriva escape-tecken. Du kan också använda en literal sträng `'\bfoo\b'`, men då kan du inte ha `'` inuti strängen.
>
> Utan literala strängar hade du behövt skriva ovanstående som `"\\bfoo'd\\b"`

```toml
[preview]
enabled = [
    '''https?://(www\.)?imgur\.com/.*''',
    '''https?://(www\.)?dr\.dk/.*'''
]
```

## `exclude`

Utesluta URL:er från förhandsvisning med reguljära uttryck.

```toml
# Type: array of strings
# Values: array of regex patterns
# Default: []

[preview]
exclude = []
```

Hindra att förhandsvisningar visas för matchande URL:er:

> [!TIP]
> Använd flerradiga literala toml-strängar `'''\bfoo'd\b'''` när du skriver ett reguljärt uttryck. Då slipper du skriva escape-tecken. Du kan också använda en literal sträng `'\bfoo\b'`, men då kan du inte ha `'` inuti strängen.
>
> Utan literala strängar hade du behövt skriva ovanstående som `"\\bfoo'd\\b"`

```toml
[preview]
exclude = [
    '''https?://(www\.)?example\.com/.*''',
    '''https?://(www\.)?spam-site\.net/.*'''
]
```

## `max_per_message`

Högsta antal förhandsvisningar som visas för ett enskilt meddelande.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 1

[preview]
max_per_message = 1
```

## `card`

Inställningar för kortförhandsvisning.

```toml
[preview.card]
exclude = "*" # hide card previews in all channels
include = { channels = ["#woggle"] } # show card previews in #woggle
```

### `hide_url`

Döljer URL:er i meddelanden när deras kortförhandsvisning syns och angivet villkor är uppfyllt.

| Villkor               | Beskrivning                                                                       |
| --------------------- | --------------------------------------------------------------------------------- |
| `"trailing"`          | URL:en döljs när den står sist i ett meddelande och dess kortförhandsvisning syns. |
| `"contains-only-url"` | URL:en döljs när den är hela meddelandet.                                         |
| `"never"`             | URL:er döljs aldrig.                                                              |

```toml
# Type: string
# Values: "trailing", "contains-only-url", or "never"
# Default: "never"

[preview.card]
hide_url = "contains-only-url"
```

### `show_image`

Visa bild i kortförhandsvisningar.

```toml
# Type: boolean
# Values: true, false
# Default: true

[preview.card]
show_image = true
```

### `round_image_corners`

Runda av hörnen på bilden i kortförhandsvisningen (om den visas).

```toml
# Type: boolean
# Values: true, false
# Default: true

[preview.card]
round_image_corners = true
```

### `max_width`

Kortets största bredd i pixlar.

```toml
# Type: number
# Values: any positive number
# Default: 400.0

[preview.card]
max_width = 400.0
```

### `description_max_height`

Beskrivningstextens största höjd i pixlar.

```toml
# Type: number
# Values: any positive number
# Default: 100.0

[preview.card]
description_max_height = 100.0
```

### `image_max_height`

Bildens största höjd i kortförhandsvisningen i pixlar.

```toml
# Type: number
# Values: any positive number
# Default: 200.0

[preview.card]
image_max_height = 200.0
```

### `image_action`

Åtgärd när du klickar på bilden i kortförhandsvisningen.

| Åtgärd                | Beskrivning                                                                       |
| --------------------- | --------------------------------------------------------------------------------- |
| `"open-url"`          | Öppna URL:en i webbläsaren.                                                       |
| `"open-image-url"`    | Öppna bildens URL i webbläsaren.                                                  |
| `"preview"`           | Visa en större version av bilden i programmet.                                    |

```toml
# Type: string
# Values: "open-url", "open-image-url", "preview"
# Default: "open-url"

[preview.card]
image_action = "preview"
```

### `exclude`

[Uteslutningsvillkor](sv-Inclusion-Exclusion-Conditions) för när kortförhandsvisningar
döljs. Inkluderingsvillkor går före uteslutningsvillkor.
Du kan också utesluta alla villkor genom att sätta värdet till `"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.card]
exclude = { criteria = [{ server_message = "topic", channel = "#linux" }] } # exclude previews from topic messages in #linux
```

### `include`

[Inkluderingsvillkor](sv-Inclusion-Exclusion-Conditions) för när kortförhandsvisningar
visas. Kortförhandsvisningar visas i alla villkor (när de är på) om de inte
uttryckligen utesluts, så den här inställningen spelar bara roll tillsammans med
inställningen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.card]
include = { users = ["BridgeBot"] }
```

### `description_decode_html`

`og:description` är alltid en sträng, men eftersom den är i HTML måste den
escapas. Ibland kan du få dubbelescapade poster i det här fältet, och den här
inställningen låter dig hantera det.

> [!WARNING]
> Det här alternativet kan förstöra medvetet skapade `og:description`-poster som är tänkta att innehålla
> HTML-escapekoder.

```toml
# Type: boolean or array of strings
# Values: true, false, or array of regex patterns
# Default: false

[preview.card]
description_decode_html = true
```

För att tillåta bara vissa domäner kan du använda en lista med reguljära uttryck.

> [!TIP]
> Använd flerradiga literala toml-strängar `'''\bfoo'd\b'''` när du skriver ett reguljärt uttryck. Då slipper du skriva escape-tecken. Du kan också använda en literal sträng `'\bfoo\b'`, men då kan du inte ha `'` inuti strängen.
>
> Utan literala strängar hade du behövt skriva ovanstående som `"\\bfoo'd\\b"`

```toml
[preview.card]
description_decode_html = [
    '''https?://(www\.)?github\.com/.*''',
]
```

## `image`

Inställningar för bildförhandsvisning.

```toml
[preview.image]
exclude = "*" # hide image previews in all channels
include = { channels = ["#woggle"] } # show image previews in #woggle
```

### `action`

Åtgärd när du klickar på en bild. `open-url` öppnar bilden i webbläsaren och `preview` visar en större version av bilden i programmet.

```toml
# Type: string
# Values: "open-url", "preview"
# Default: "preview"

[preview.image]
action = "preview"
```

### `hide_url`

Döljer URL:er i meddelanden när deras bildförhandsvisning syns och angivet villkor är uppfyllt.

| Villkor               | Beskrivning                                                                        |
| --------------------- | ---------------------------------------------------------------------------------- |
| `"trailing"`          | URL:en döljs när den står sist i ett meddelande och dess bildförhandsvisning syns. |
| `"contains-only-url"` | URL:en döljs när den är hela meddelandet.                                          |
| `"never"`             | URL:er döljs aldrig.                                                               |

```toml
# Type: string
# Values: "trailing", "contains-only-url", or "never"
# Default: "contains-only-url"

[preview.image]
hide_url = "trailing"
```

### `round_corners`

Runda av hörnen på bilden.

```toml
# Type: boolean
# Values: true, false
# Default: true

[preview.image]
round_corners = true
```

### `max_width`

Bildens största bredd i pixlar.

```toml
# Type: number
# Values: any positive number
# Default: 550.0

[preview.image]
max_width = 550.0
```

### `max_height`

Bildens största höjd i pixlar.

```toml
# Type: number
# Values: any positive number
# Default: 350.0

[preview.image]
max_height = 350.0
```

### `exclude`

[Uteslutningsvillkor](sv-Inclusion-Exclusion-Conditions) för när bildförhandsvisningar
döljs. Inkluderingsvillkor går före uteslutningsvillkor.
Du kan också utesluta alla villkor genom att sätta värdet till `"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.image]
exclude = { criteria = [{ server_message = "topic", channel = "#linux" }] } # exclude previews from topic messages in #linux
```

### `include`

[Inkluderingsvillkor](sv-Inclusion-Exclusion-Conditions) för när bildförhandsvisningar
visas. Bildförhandsvisningar visas i alla villkor (när de är på)
om de inte uttryckligen utesluts, så den här inställningen spelar bara roll tillsammans med
inställningen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.image]
include = { users = ["BridgeBot"] }
```

### `animation`

Styr när GIF-bilder spelas. Standard är `"animate-on-hover"`.

Med `"animate-on-hover"` spelas GIF-bilder i chatten när du håller muspekaren över dem. Det
fungerar också för bilder i länkkort. Om du flyttar bort musen, rullar förbi bilden,
byter buffert eller lämnar fönstret stoppas den. När du flyttar bort musen ligger
den aktuella bildrutan kvar på skärmen. Håll muspekaren över igen för att börja om.

Om du öppnar en bild med [förhandsvisningsåtgärden](#action) spelas den också. Den stoppas när
du stänger förhandsvisningen eller lämnar dess fönster. När du kommer tillbaka till fönstret börjar den
om. Bilder i länkkort kan också använda sin [förhandsvisningsåtgärd](#image_action).

Använd `"animate-on-preview-action"` för att bara spela GIF-bilder när du öppnar bildens
förhandsvisning. Använd `"disabled"` för att stänga av GIF-animationer.

```toml
# Type: string
# Values: "animate-on-hover", "animate-on-preview-action", "disabled"
# Default: "animate-on-hover"

[preview.image]
animation = "animate-on-hover"
```

## `image_cache`

Inställningar för hur bildcachen hanteras. Cachen lagras i:

- Windows: `%AppData%\Roaming\Local\woggle\previews\images\`
- macOS: `~/Library/Caches/woggle/previews/images/` eller `$HOME/.cache/woggle/previews/images/`
- Linux: `$XDG_CACHE_HOME/woggle/previews/images/`, `$HOME/.cache/woggle/previews/images/` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/cache/woggle/previews/images/` (Flatpak)

### `max_size`

Största storlek i MB för cachade förhandsvisningsbilder, eller `"unlimited"` för obegränsad bildcache (rekommenderas inte).

```toml
# Type: integer
# Values: any non-negative integer or "unlimited"
# Default: 500

[preview.request.image_cache]
max_size = 500
```

### `trim_interval`

Rensa bildcachen efter var N:e lyckade bildsparning. Sätt värdet till `"first-save-only"` för att stänga av periodisk rensning och bara rensa vid den första sparningen i bildcachen per programsession.

```toml
# Type: integer
# Values: any non-negative integer or "first-save-only"
# Default: 32

[preview.request.image_cache]
trim_interval = 32
```

## `request`

Förfrågningsinställningar för förhandsvisningar.

### `user_agent`

User-Agent som skickas när länkförhandsvisningar hämtas. Standardvärdet är `Woggle/<version>` och kan ändras för webbplatser som kräver en webbläsarliknande User-Agent.

```toml
# Type: string
# Values: any string
# Default: "Woggle/<version>"

[preview.request]
user_agent = "Woggle/2026.10"
```

### `timeout_ms`

Tidsgräns för förfrågningar i millisekunder. Standard är 10 s.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 10000

[preview.request]
timeout_ms = 10000
```

### `max_image_size`

Största bildstorlek i byte. Det hindrar att för stora svar laddas ner. Standard är 10 MB.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 10485760

[preview.request]
max_image_size = 10485760
```

### `max_scrape_size`

Största antal byte som strömmas när opengraph-metadata hämtas innan förfrågan avbryts. Det hindrar att för stora svar laddas ner. Standard är 500 kB.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 512000

[preview.request]
max_scrape_size = 512000
```

### `concurrency`

Antal samtidiga förfrågningar som tillåts när förhandsvisningar hämtas. Sänk det för att undvika hastighetsbegränsning (rate limiting).

```toml
# Type: integer
# Values: any non-negative integer
# Default: 4

[preview.request]
concurrency = 4
```

### `delay_ms`

Antal millisekunder att vänta innan en ny förhandsvisning begärs när antalet begärda förhandsvisningar är större än `concurrency`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 500

[preview.request]
delay_ms = 500
```
