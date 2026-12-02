# Forhåndsvisning

*Oversatt fra [engelsk](no-Preview). Rediger gjerne på GitHub.*

Innstillinger for URL-forhåndsvisning i Woggle.

## `enabled`

Slå forhåndsvisning på eller av globalt med en boolsk verdi, eller slå den på bare for URL-er som treffer bestemte regex-mønstre.

```toml
# Type: boolean or array of strings
# Values: true, false, or array of regex patterns
# Default: true

[preview]
enabled = true
```

Vis bare forhåndsvisning for URL-er som treffer:

> [!TIP]
> Bruk TOMLs flerlinjede literale strenger `'''\bfoo'd\b'''` når du skriver et regex. Da slipper du å escape tegn. Du kan også bruke en literal streng `'\bfoo\b'`, men da kan du ikke bruke `'` inni strengen.
>
> Uten literale strenger måtte du skrevet det over som `"\\bfoo'd\\b"`

```toml
[preview]
enabled = [
    '''https?://(www\.)?imgur\.com/.*''',
    '''https?://(www\.)?dr\.dk/.*'''
]
```

## `exclude`

Utelat URL-er fra forhåndsvisning ved å oppgi regex-mønstre.

```toml
# Type: array of strings
# Values: array of regex patterns
# Default: []

[preview]
exclude = []
```

Hindre at forhåndsvisning vises for URL-er som treffer:

> [!TIP]
> Bruk TOMLs flerlinjede literale strenger `'''\bfoo'd\b'''` når du skriver et regex. Da slipper du å escape tegn. Du kan også bruke en literal streng `'\bfoo\b'`, men da kan du ikke bruke `'` inni strengen.
>
> Uten literale strenger måtte du skrevet det over som `"\\bfoo'd\\b"`

```toml
[preview]
exclude = [
    '''https?://(www\.)?example\.com/.*''',
    '''https?://(www\.)?spam-site\.net/.*'''
]
```

## `max_per_message`

Maksimalt antall forhåndsvisninger som vises for én enkelt melding.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 1

[preview]
max_per_message = 1
```

## `card`

Innstillinger for kortforhåndsvisning.

```toml
[preview.card]
exclude = "*" # hide card previews in all channels
include = { channels = ["#woggle"] } # show card previews in #woggle
```

### `hide_url`

Skjuler URL-er i meldinger når kortforhåndsvisningen deres er synlig og den angitte betingelsen er oppfylt.

| Betingelse            | Beskrivelse                                                                       |
| --------------------- | --------------------------------------------------------------------------------- |
| `"trailing"`          | URL-en skjules når den står sist i en melding og kortforhåndsvisningen er synlig. |
| `"contains-only-url"` | URL-en skjules når den er hele meldingen.                                         |
| `"never"`             | URL-er skjules aldri.                                                             |

```toml
# Type: string
# Values: "trailing", "contains-only-url", or "never"
# Default: "never"

[preview.card]
hide_url = "contains-only-url"
```

### `show_image`

Vis bilde i kortforhåndsvisninger.

```toml
# Type: boolean
# Values: true, false
# Default: true

[preview.card]
show_image = true
```

### `round_image_corners`

Rund av hjørnene på bildet i kortforhåndsvisningen (hvis det vises).

```toml
# Type: boolean
# Values: true, false
# Default: true

[preview.card]
round_image_corners = true
```

### `max_width`

Maksimal bredde på kortet i piksler.

```toml
# Type: number
# Values: any positive number
# Default: 400.0

[preview.card]
max_width = 400.0
```

### `description_max_height`

Maksimal høyde på beskrivelsesteksten i piksler.

```toml
# Type: number
# Values: any positive number
# Default: 100.0

[preview.card]
description_max_height = 100.0
```

### `image_max_height`

Maksimal høyde på bildet i kortforhåndsvisningen i piksler.

```toml
# Type: number
# Values: any positive number
# Default: 200.0

[preview.card]
image_max_height = 200.0
```

### `image_action`

Handling når du klikker på bildet i kortforhåndsvisningen.

| Handling              | Beskrivelse                                                                       |
| --------------------- | --------------------------------------------------------------------------------- |
| `"open-url"`          | Åpne URL-en i nettleseren.                                                        |
| `"open-image-url"`    | Åpne bilde-URL-en i nettleseren.                                                  |
| `"preview"`           | Vis en større versjon av bildet i programmet.                                     |

```toml
# Type: string
# Values: "open-url", "open-image-url", "preview"
# Default: "open-url"

[preview.card]
image_action = "preview"
```

### `exclude`

[Ekskluderingsbetingelser](no-Inclusion-Exclusion-Conditions) for når kortforhåndsvisninger
skjules. Inkluderingsbetingelser har forrang over ekskluderingsbetingelser.
Du kan også ekskludere alle betingelser ved å sette verdien til `"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.card]
exclude = { criteria = [{ server_message = "topic", channel = "#linux" }] } # exclude previews from topic messages in #linux
```

### `include`

[Inkluderingsbetingelser](no-Inclusion-Exclusion-Conditions) for når kortforhåndsvisninger
vises. Kortforhåndsvisninger vises under alle betingelser (når de er slått på) med mindre de er
eksplisitt ekskludert, så denne innstillingen er bare relevant sammen med innstillingen
`exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.card]
include = { users = ["BridgeBot"] }
```

### `description_decode_html`

`og:description` er alltid en streng, men fordi den står i HTML, må den
escapes. Noen ganger kan du få oppføringer som er escapet to ganger i dette feltet, og denne
innstillingen lar deg håndtere det.

> [!WARNING]
> Å bruke dette valget kan ødelegge `og:description`-oppføringer som med vilje er laget for å inneholde
> HTML-escape-koder.

```toml
# Type: boolean or array of strings
# Values: true, false, or array of regex patterns
# Default: false

[preview.card]
description_decode_html = true
```

For å tillate bare bestemte domener kan du bruke en liste med regex-mønstre.

> [!TIP]
> Bruk TOMLs flerlinjede literale strenger `'''\bfoo'd\b'''` når du skriver et regex. Da slipper du å escape tegn. Du kan også bruke en literal streng `'\bfoo\b'`, men da kan du ikke bruke `'` inni strengen.
>
> Uten literale strenger måtte du skrevet det over som `"\\bfoo'd\\b"`

```toml
[preview.card]
description_decode_html = [
    '''https?://(www\.)?github\.com/.*''',
]
```

## `image`

Innstillinger for bildeforhåndsvisning.

```toml
[preview.image]
exclude = "*" # hide image previews in all channels
include = { channels = ["#woggle"] } # show image previews in #woggle
```

### `action`

Handling når du klikker på et bilde. `open-url` åpner bildet i nettleseren, og `preview` viser en større versjon av bildet i programmet.

```toml
# Type: string
# Values: "open-url", "preview"
# Default: "preview"

[preview.image]
action = "preview"
```

### `hide_url`

Skjuler URL-er i meldinger når bildeforhåndsvisningen deres er synlig og den angitte betingelsen er oppfylt.

| Betingelse            | Beskrivelse                                                                        |
| --------------------- | ---------------------------------------------------------------------------------- |
| `"trailing"`          | URL-en skjules når den står sist i en melding og bildeforhåndsvisningen er synlig. |
| `"contains-only-url"` | URL-en skjules når den er hele meldingen.                                          |
| `"never"`             | URL-er skjules aldri.                                                              |

```toml
# Type: string
# Values: "trailing", "contains-only-url", or "never"
# Default: "contains-only-url"

[preview.image]
hide_url = "trailing"
```

### `round_corners`

Rund av hjørnene på bildet.

```toml
# Type: boolean
# Values: true, false
# Default: true

[preview.image]
round_corners = true
```

### `max_width`

Maksimal bredde på bildet i piksler.

```toml
# Type: number
# Values: any positive number
# Default: 550.0

[preview.image]
max_width = 550.0
```

### `max_height`

Maksimal høyde på bildet i piksler.

```toml
# Type: number
# Values: any positive number
# Default: 350.0

[preview.image]
max_height = 350.0
```

### `exclude`

[Ekskluderingsbetingelser](no-Inclusion-Exclusion-Conditions) for når bildeforhåndsvisninger
skjules. Inkluderingsbetingelser har forrang over ekskluderingsbetingelser.
Du kan også ekskludere alle betingelser ved å sette verdien til `"all"` eller `"*"`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.image]
exclude = { criteria = [{ server_message = "topic", channel = "#linux" }] } # exclude previews from topic messages in #linux
```

### `include`

[Inkluderingsbetingelser](no-Inclusion-Exclusion-Conditions) for når bildeforhåndsvisninger
vises. Bildeforhåndsvisninger vises under alle betingelser (når de er slått på)
med mindre de er eksplisitt ekskludert, så denne innstillingen er bare relevant sammen med
innstillingen `exclude`.

```toml
# Type: inclusion/exclusion conditions
# Values: any inclusion/exclusion conditions
# Default: not set

[preview.image]
include = { users = ["BridgeBot"] }
```

### `animation`

Styr når GIF-er spilles av. Standard er `"animate-on-hover"`.

Med `"animate-on-hover"` spilles GIF-er av i chatten når du holder musepekeren over dem. Dette fungerer
også for bilder i lenkekort. Hvis du flytter musen bort, ruller forbi bildet,
bytter buffer eller forlater vinduet, stopper den. Når du flytter musen bort, blir
den gjeldende ruten stående på skjermen. Hold musen over igjen for å starte på nytt.

Å åpne et bilde med [forhåndsvisningshandlingen](#action) spiller det også av. Det stopper når
du lukker forhåndsvisningen eller forlater vinduet. Når du kommer tilbake til vinduet, starter det
på nytt. Bilder i lenkekort kan også bruke sin [forhåndsvisningshandling](#image_action).

Bruk `"animate-on-preview-action"` for å spille av GIF-er bare når du åpner
bildeforhåndsvisningen. Bruk `"disabled"` for å slå av GIF-animasjoner.

```toml
# Type: string
# Values: "animate-on-hover", "animate-on-preview-action", "disabled"
# Default: "animate-on-hover"

[preview.image]
animation = "animate-on-hover"
```

## `image_cache`

Innstillinger for hvordan bildebufferet (cache) styres. Bufferet lagres her:

- Windows: `%AppData%\Roaming\Local\woggle\previews\images\`
- macOS: `~/Library/Caches/woggle/previews/images/` eller `$HOME/.cache/woggle/previews/images/`
- Linux: `$XDG_CACHE_HOME/woggle/previews/images/`, `$HOME/.cache/woggle/previews/images/` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/cache/woggle/previews/images/` (Flatpak)

### `max_size`

Maksimal størrelse i MB for mellomlagrede forhåndsvisningsbilder, eller `"unlimited"` for et bildebuffer uten tak (anbefales ikke).

```toml
# Type: integer
# Values: any non-negative integer or "unlimited"
# Default: 500

[preview.request.image_cache]
max_size = 500
```

### `trim_interval`

Rydd bildebufferet for hver N vellykkede bildelagringer. Sett til `"first-save-only"` for å slå av jevnlig rydding, og bare rydde ved første lagring i bildebufferet per programøkt.

```toml
# Type: integer
# Values: any non-negative integer or "first-save-only"
# Default: 32

[preview.request.image_cache]
trim_interval = 32
```

## `request`

Forespørselsinnstillinger for forhåndsvisninger.

### `user_agent`

User-Agent som sendes når lenkeforhåndsvisninger hentes. Standard er `Woggle/<version>`, og den kan overstyres for nettsteder som krever en nettleserlignende User-Agent.

```toml
# Type: string
# Values: any string
# Default: "Woggle/<version>"

[preview.request]
user_agent = "Woggle/2026.10"
```

### `timeout_ms`

Tidsavbrudd for forespørsler i millisekunder. Standard er 10 s.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 10000

[preview.request]
timeout_ms = 10000
```

### `max_image_size`

Maksimal bildestørrelse i byte. Dette hindrer nedlasting av svar som er for store. Standard er 10 MB.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 10485760

[preview.request]
max_image_size = 10485760
```

### `max_scrape_size`

Maksimalt antall byte som strømmes når det skrapes etter opengraph-metadata, før forespørselen avbrytes. Dette hindrer nedlasting av svar som er for store. Standard er 500 kB.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 512000

[preview.request]
max_scrape_size = 512000
```

### `concurrency`

Antall samtidige forespørsler som tillates for å hente forhåndsvisninger. Sett denne lavere for å unngå rate-limiting.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 4

[preview.request]
concurrency = 4
```

### `delay_ms`

Antall millisekunder å vente før en ny forhåndsvisning forespørres når antall forespurte forhåndsvisninger > `concurrency`.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 500

[preview.request]
delay_ms = 500
```
