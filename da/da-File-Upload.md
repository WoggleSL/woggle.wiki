# Filupload

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-File-Upload)

Konfigurationsindstillinger for filuploads via filehost. Se [guiden til filuploads](da-File-Uploads) for opsætning.

## `enabled`

Aktivér eller deaktivér al filuploadfunktionalitet.

```toml
# Type: boolean
# Values: true, false
# Default: true

[filehost]
enabled = false
```

## `button`

Vis upload-knappen (<kbd>+</kbd>) i beskedinputfeltet.

```toml
# Type: boolean
# Values: true, false
# Default: true

[filehost]
button = false
```

## `paste`

Tillad upload af filer fra udklipsholderen ved at kopiere filen/filerne og indsætte dem i et inputfelt.

```toml
# Type: boolean
# Values: true, false
# Default: true

[filehost]
paste = false
```

<a name="file-drop"></a>
## `file_drop`

Håndtér filer, der slippes ned i vinduet, og upload dem til den fokuserede buffer (understøttes ikke på Wayland).

```toml
# Type: boolean
# Values: true, false
# Default: false

[filehost]
file_drop = true
```
