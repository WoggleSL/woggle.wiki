# Logge

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Logs)

Tilpas, hvad der skrives til Woggles logge i programmet og i filer.

## `pane_level`

Det mindst presserende (mest udførlige) logniveau, der registreres i logruden.
F.eks. registrerer en `pane_level`-indstilling på `"info"` alle `ERROR`-, `WARN`- og `INFO`-beskeder i logruden.
Logruden indeholder kun logbeskeder siden Woggle blev startet.  Logbeskeder, der ikke registreres i logruden, kan stadig findes i logfilerne.

```toml
# Type: string
# Values: "off", "error", "warn", "info", "debug", "trace"
# Default: "info"

[logs]
pane_level = "info"
```

## Filer

Logfiler navngives efter tidspunktet for Woggles start med [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html)-formatet `halloy.%Y-%m-%d-%H-%M-%S.log`.  De findes i logfilmappen:

* Windows: `%AppData%\Roaming\woggle\logs\`
* macOS: `~/Library/Application Support/woggle/logs` or `$HOME/.local/share/woggle/logs`
* Linux: `$XDG_DATA_HOME/woggle/logs`, `$HOME/.local/share/woggle/logs`, or `$HOME/.var/app/io.github.WoggleSL.Woggle/data/woggle/logs` (Flatpak)

## `file_level`

Det mindst presserende (mest udførlige) logniveau, der registreres i logfiler.
F.eks. registrerer en `file_level`-indstilling på `"debug"` alle `ERROR`-, `WARN`-, `INFO`- og `DEBUG`-beskeder i logfilen.

> [!WARNING]
> Ændringer af file_level kræver en genstart af programmet, før de træder i kraft.

```toml
# Type: string
# Values: "off", "error", "warn", "info", "debug", "trace"
# Default: "debug"

[logs]
file_level = "debug"
```

## `max_file_count`

Antallet af logfiler, der gemmes i [logfilmappen](#filer).

```toml
# Type: non-negative integer
# Values: any non-negative integer
# Default: 4

[logs]
max_file_count = 0
```

### `file_timestamp`

Tidszone, der bruges til Woggle-leverede tidsstempler i logfilerne og deres filnavne.  `"local"` bruger systemets lokale tidszone, og `"utc"` bruger UTC-tidszonen (kan være sværere at forstå, men er stabil, hvis systemet skifter tidszone).

```toml
# Type: string
# Values: "local", "utc"
# Default: "local"

[logs]
file_timestamp = "utc"
```
