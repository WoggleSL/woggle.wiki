# Filuppladdning

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-File-Upload)

Konfigurationsalternativ för filuppladdning via filhost. Se [guiden Filuppladdningar](sv-File-Uploads) för installationsanvisningar.

## `enabled`

Slå på eller av all funktionalitet för filuppladdning.

```toml
# Type: boolean
# Values: true, false
# Default: true

[filehost]
enabled = false
```

## `button`

Visa uppladdningsknappen (<kbd>+</kbd>) i meddelandefältet.

```toml
# Type: boolean
# Values: true, false
# Default: true

[filehost]
button = false
```

## `paste`

Tillåt uppladdning av filer från urklipp genom att kopiera filen/filerna och klistra in i ett inmatningsfält.

```toml
# Type: boolean
# Values: true, false
# Default: true

[filehost]
paste = false
```

<a name="file-drop"></a>
## `file_drop`

Hantera filer som släpps i fönstret och ladda upp dem i den fokuserade bufferten (stöds inte på Wayland).

```toml
# Type: boolean
# Values: true, false
# Default: false

[filehost]
file_drop = true
```
