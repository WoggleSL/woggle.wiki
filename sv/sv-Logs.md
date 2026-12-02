# Loggar

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Logs)

Anpassa vad som skrivs till Woggles loggar i programmet och i filer.

## `pane_level`

Den minst brådskande (mest utförliga) loggnivån som ska registreras i loggrutan.
T.ex. registrerar `pane_level` med värdet `"info"` alla `ERROR`-, `WARN`- och `INFO`-meddelanden i loggrutan.
Loggrutan innehåller bara loggmeddelanden sedan Woggle startades. Loggmeddelanden som inte registreras i loggrutan kan ändå finnas i loggfilerna.

```toml
# Type: string
# Values: "off", "error", "warn", "info", "debug", "trace"
# Default: "info"

[logs]
pane_level = "info"
```

## Filer

Loggfilerna döps efter starttiden för Woggle, med [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html)-formatet `halloy.%Y-%m-%d-%H-%M-%S.log`. De finns i loggmappen:

* Windows: `%AppData%\Roaming\woggle\logs\`
* macOS: `~/Library/Application Support/woggle/logs` eller `$HOME/.local/share/woggle/logs`
* Linux: `$XDG_DATA_HOME/woggle/logs`, `$HOME/.local/share/woggle/logs` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/data/woggle/logs` (Flatpak)

## `file_level`

Den minst brådskande (mest utförliga) loggnivån som ska registreras i loggfilerna.
T.ex. registrerar `file_level` med värdet `"debug"` alla `ERROR`-, `WARN`-, `INFO`- och `DEBUG`-meddelanden i loggfilen.

> [!WARNING]
> Ändringar av file_level kräver att programmet startas om för att gälla.

```toml
# Type: string
# Values: "off", "error", "warn", "info", "debug", "trace"
# Default: "debug"

[logs]
file_level = "debug"
```

## `max_file_count`

Antalet loggfiler som sparas i [loggmappen](#filer).

```toml
# Type: non-negative integer
# Values: any non-negative integer
# Default: 4

[logs]
max_file_count = 0
```

### `file_timestamp`

Tidszon som används för tidsstämplar som Woggle skapar i loggfilerna och deras filnamn. `"local"` använder systemets lokala tidszon och `"utc"` använder UTC (kan vara svårare att förstå, men är stabilt om systemet byter tidszon).

```toml
# Type: string
# Values: "local", "utc"
# Default: "local"

[logs]
file_timestamp = "utc"
```
