# Filopplasting

*Oversatt fra [engelsk](no-File-Upload). Rediger gjerne på GitHub.*

Innstillinger for filopplasting via filehost. Se [guiden for filopplasting](no-File-Uploads) for oppsett.

## `enabled`

Slå all funksjonalitet for filopplasting på eller av.

```toml
# Type: boolean
# Values: true, false
# Default: true

[filehost]
enabled = false
```

## `button`

Vis opplastingsknappen (<kbd>+</kbd>) i meldingsfeltet.

```toml
# Type: boolean
# Values: true, false
# Default: true

[filehost]
button = false
```

## `paste`

Tillat opplasting av filer fra utklippstavlen ved å kopiere filen(e) og lime dem inn i et inndatafelt.

```toml
# Type: boolean
# Values: true, false
# Default: true

[filehost]
paste = false
```

<a name="file-drop"></a>
## `file_drop`

Håndter filer som slippes i vinduet, og last dem opp i bufferen som har fokus (støttes ikke på Wayland).

```toml
# Type: boolean
# Values: true, false
# Default: false

[filehost]
file_drop = true
```
