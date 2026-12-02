# Forhåndsvisning

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Preview)

Indstillinger for URL-forhåndsvisning i Woggle.

## `enabled`

Aktivér eller deaktivér forhåndsvisninger globalt med en boolsk værdi, eller aktivér dem selektivt for URL'er, der matcher bestemte regex-mønstre.

```toml
# Type: boolean or array of strings
# Values: true, false, or array of regex patterns
# Default: true

[preview]
enabled = true
```

Vis kun forhåndsvisninger for matchende URL'er:

> [!TIP]
> Brug toml-literal-strenge over flere linjer `'''\bfoo'd\b'''`, når du skriver et regulært udtryk. Det giver dig mulighed for at skrive udtrykket uden escaping. Du kan også bruge en literal streng `'\bfoo\b'`, men så kan du ikke bruge `'` inde i strengen.
>
> Uden literal-strenge skulle du skrive ovenstående som `"\\bfoo'd\\b"`

```toml
[preview]
enabled = [
    '''https?://(www\.)?imgur\.com/.*''',
    '''https?://(www\.)?dr\.dk/.*'''
]
```

## `exclude`

Udeluk URL'er fra at vise forhåndsvisninger ved at angive regex-mønstre.

```toml
# Type: array of strings
# Values: array of regex patterns
# Default: []

[preview]
exclude = []
```

Forhindr forhåndsvisninger i at blive vist for matchende URL'er:

> [!TIP]
> Brug toml-literal-strenge over flere linjer `'''\bfoo'd\b'''`, når du skriver et regulært udtryk. Det giver dig mulighed for at skrive udtrykket uden escaping. Du kan også bruge en literal streng `'\bfoo\b'`, men så kan du ikke bruge `'` inde i strengen.
>
> Uden literal-strenge skulle du skrive ovenstående som `"\\bfoo'd\\b"`

```toml
[preview]
exclude = [
    '''https?://(www\.)?example\.com/.*''',
    '''https?://(www\.)?spam-site\.net/.*'''
]
```

## `max_per_message`

Maksimalt antal forhåndsvisninger, der vises for en enkelt besked.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 1

[preview]
max_per_message = 1
```

## `card`

Specifikke indstillinger for kortforhåndsvisning.

```toml
[preview.card]
exclude = "*" # hide card previews in all channels
include = { channels = ["#woggle"] } # show card previews in #woggle
```

### `hide_url`

Skjuler URL(er) i beskeder, når deres kortforhåndsvisning er synlig, og den angivne betingelse er opfyldt.

| Betingelse            | Beskrivelse                                                                       |
| --------------------- | --------------------------------------------------------------------------------- |
| `"trailing"`          | URL'en skjules, når den står til sidst i en besked, og dens kortforhåndsvisning er synlig. |
| `"contains-only-url"` | URL'en skjules, når den er hele beskeden.                                         |
| `"never"`             | URL'er skjules aldrig.                                                            |

```toml
# Type: string
# Values: "trailing", "contains-only-url", or "never"
# Default: "never"

[preview.card]
hide_url = "contains-only-url"
```

### `show_image`

Vis billede i kortforhåndsvisninger.

```toml
# Type: boolean
# Values: true, false
# Default: true

[preview.card]
show_image = true
```

### `round_image_corners`

Afrund hjørnerne på billedet i kortforhåndsvisningen (hvis det vises).

```toml
# Type: boolean
# Values: true, false
# Default: true

[preview.card]
round_image_corners = true
```

### `max_width`

Kortets maksimale bredde i pixels.

```toml
# Type: number
# Values: any positive number
# Default: 400.0

[preview.card]
max_width = 400.0
```

### `description_max_height`

Beskrivelsesteksts maksimale højde i pixels.

```toml
# Type: number
# Values: any positive number
# Default: 100.0

[preview.card]
description_max_height = 100.0
```

### `image_max_height`

Billedets maksimale højde i kortforhåndsvisningen i pixels.

```toml
# Type: number
# Values: any positive number
# Default: 200.0

[preview.card]
image_max_height = 200.0
```

### `image_action`

Handling ved klik på billedet i kortforhåndsvisningen.

| Handling              | Beskrivelse                                                                       |
| --------------------- | --------------------------------------------------------------------------------- |
| `"open-url"`          | Åbn URL'en i browseren.                                                           |
| `"open-image-url"`    | Åbn billedets URL i browseren.                                                    |
| `"preview"`           | Vis en større version af billedet i programmet.                                   |

```toml
# Type: string
# Values: "open-url", "open-image-url", "preview"
# Default: "open-url"

[preview.card]
image_action = "preview"
```

### `exclude`

[Eksklusionsbetingelser](da-Inclusion-Exclusion-Conditions) for, hvornår kortforhåndsvisninger
skjules. Inklusionsbetingelser har forrang over eksklusionsbetingelser.
Du kan også udelukke alle betingelser ved at sætte den til `"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.card]
exclude = { criteria = [{ server_message = "topic", channel = "#linux" }] } # exclude previews from topic messages in #linux
```

### `include`

[Inklusionsbetingelser](da-Inclusion-Exclusion-Conditions) for, hvornår kortforhåndsvisninger
vises. Kortforhåndsvisninger vises under alle betingelser (når de er aktiveret), medmindre de
udtrykkeligt er udelukket, så denne indstilling er kun relevant i kombination med
indstillingen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.card]
include = { users = ["BridgeBot"] }
```

### `description_decode_html`

`og:description` er altid en streng, men fordi den står i HTML, skal den
escapes. Nogle gange kan du få dobbelt-escapede poster i dette felt, og denne
indstilling lader dig håndtere den situation.

> [!WARNING]
> Brug af denne indstilling kan ødelægge med vilje oprettede `og:description`-poster, der skal indeholde
> HTML-escape-koder.

```toml
# Type: boolean or array of strings
# Values: true, false, or array of regex patterns
# Default: false

[preview.card]
description_decode_html = true
```

For at hvidliste bestemte domæner kan du bruge en liste af regex-mønstre.

> [!TIP]
> Brug toml-literal-strenge over flere linjer `'''\bfoo'd\b'''`, når du skriver et regulært udtryk. Det giver dig mulighed for at skrive udtrykket uden escaping. Du kan også bruge en literal streng `'\bfoo\b'`, men så kan du ikke bruge `'` inde i strengen.
>
> Uden literal-strenge skulle du skrive ovenstående som `"\\bfoo'd\\b"`

```toml
[preview.card]
description_decode_html = [
    '''https?://(www\.)?github\.com/.*''',
]
```

## `image`

Specifikke indstillinger for billedforhåndsvisning.

```toml
[preview.image]
exclude = "*" # hide image previews in all channels
include = { channels = ["#woggle"] } # show image previews in #woggle
```

### `action`

Handling ved klik på et billede. `open-url` åbner billedet i browseren, og `preview` viser en større version af billedet i programmet.

```toml
# Type: string
# Values: "open-url", "preview"
# Default: "preview"

[preview.image]
action = "preview"
```

### `hide_url`

Skjuler URL(er) i beskeder, når deres billedforhåndsvisning er synlig, og den angivne betingelse er opfyldt.

| Betingelse            | Beskrivelse                                                                        |
| --------------------- | ---------------------------------------------------------------------------------- |
| `"trailing"`          | URL'en skjules, når den står til sidst i en besked, og dens billedforhåndsvisning er synlig. |
| `"contains-only-url"` | URL'en skjules, når den er hele beskeden.                                          |
| `"never"`             | URL'er skjules aldrig.                                                             |

```toml
# Type: string
# Values: "trailing", "contains-only-url", or "never"
# Default: "contains-only-url"

[preview.image]
hide_url = "trailing"
```

### `round_corners`

Afrund billedets hjørner.

```toml
# Type: boolean
# Values: true, false
# Default: true

[preview.image]
round_corners = true
```

### `max_width`

Billedets maksimale bredde i pixels.

```toml
# Type: number
# Values: any positive number
# Default: 550.0

[preview.image]
max_width = 550.0
```

### `max_height`

Billedets maksimale højde i pixels.

```toml
# Type: number
# Values: any positive number
# Default: 350.0

[preview.image]
max_height = 350.0
```

### `exclude`

[Eksklusionsbetingelser](da-Inclusion-Exclusion-Conditions) for, hvornår billedforhåndsvisninger
skjules. Inklusionsbetingelser har forrang over eksklusionsbetingelser.
Du kan også udelukke alle betingelser ved at sætte den til `"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.image]
exclude = { criteria = [{ server_message = "topic", channel = "#linux" }] } # exclude previews from topic messages in #linux
```

### `include`

[Inklusionsbetingelser](da-Inclusion-Exclusion-Conditions) for, hvornår billedforhåndsvisninger
vises. Billedforhåndsvisninger vises under alle betingelser (når de er aktiveret),
medmindre de udtrykkeligt er udelukket, så denne indstilling er kun relevant i kombination med
indstillingen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.image]
include = { users = ["BridgeBot"] }
```

### `animation`

Styr, hvornår GIF'er afspilles. Standarden er `"animate-on-hover"`.

Med `"animate-on-hover"` afspilles GIF'er i chatten, når du holder musen over dem. Det virker
også for billeder i linkkort. Hvis du flytter musen væk, ruller forbi billedet,
skifter buffer eller forlader vinduet, stopper den. Når musen flyttes væk, bliver
det aktuelle billede stående på skærmen. Hold musen over igen for at starte forfra.

Hvis et billede åbnes med [forhåndsvisningshandlingen](#action), afspilles det også. Den stopper, når
du lukker forhåndsvisningen eller forlader dens vindue. Når du vender tilbage til vinduet, starter den
forfra. Billeder i linkkort kan også bruge deres [forhåndsvisningshandling](#image_action).

Brug `"animate-on-preview-action"` for kun at afspille GIF'er, når du åbner
billedforhåndsvisningen. Brug `"disabled"` for at slå GIF-animationer fra.

```toml
# Type: string
# Values: "animate-on-hover", "animate-on-preview-action", "disabled"
# Default: "animate-on-hover"

[preview.image]
animation = "animate-on-hover"
```

## `image_cache`

Indstillinger til at styre, hvordan billedcachen administreres. Cachen gemmes i:

- Windows: `%AppData%\Roaming\Local\woggle\previews\images\`
- macOS: `~/Library/Caches/woggle/previews/images/` or `$HOME/.cache/woggle/previews/images/`
- Linux: `$XDG_CACHE_HOME/woggle/previews/images/`, `$HOME/.cache/woggle/previews/images/`, or `$HOME/.var/app/io.github.WoggleSL.Woggle/cache/woggle/previews/images/` (Flatpak)

### `max_size`

Maksimal størrelse i MB for cachede forhåndsvisningsbilleder, eller `"unlimited"` for en ubegrænset billedcache (anbefales ikke).

```toml
# Type: integer
# Values: any non-negative integer or "unlimited"
# Default: 500

[preview.request.image_cache]
max_size = 500
```

### `trim_interval`

Kør beskæring af billedcachen for hver N vellykkede billedgemninger. Sæt til `"first-save-only"` for at slå periodisk beskæring fra og kun beskære ved den første gemning i billedcachen pr. programsession.

```toml
# Type: integer
# Values: any non-negative integer or "first-save-only"
# Default: 32

[preview.request.image_cache]
trim_interval = 32
```

## `request`

Anmodningsindstillinger for forhåndsvisninger.

### `user_agent`

Den User-Agent, der sendes, når linkforhåndsvisninger hentes. Standarden er `Woggle/<version>`, og den kan tilsidesættes for websteder, der kræver en browserlignende User-Agent.

```toml
# Type: string
# Values: any string
# Default: "Woggle/<version>"

[preview.request]
user_agent = "Woggle/2026.10"
```

### `timeout_ms`

Timeout for anmodninger i millisekunder. Standarden er 10 s.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 10000

[preview.request]
timeout_ms = 10000
```

### `max_image_size`

Maksimal billedstørrelse i bytes. Det forhindrer download af svar, der er for store. Standarden er 10 MB.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 10485760

[preview.request]
max_image_size = 10485760
```

### `max_scrape_size`

Maksimalt antal bytes, der streames ved scraping efter opengraph-metadata, før anmodningen annulleres. Det forhindrer download af svar, der er for store. Standarden er 500 kB.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 512000

[preview.request]
max_scrape_size = 512000
```

### `concurrency`

Antal tilladte samtidige anmodninger ved hentning af forhåndsvisninger. Reducér det for at undgå rate-begrænsning.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 4

[preview.request]
concurrency = 4
```

### `delay_ms`

Antal millisekunder, der ventes, før en ny forhåndsvisning anmodes, når antallet af anmodede forhåndsvisninger > `concurrency`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 500

[preview.request]
delay_ms = 500
```
