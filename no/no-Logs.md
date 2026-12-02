# Logger

*Oversatt fra [engelsk](no-Logs). Rediger gjerne på GitHub.*

Tilpass hva som skrives til Woggles logger i programmet og i loggfiler.

## `pane_level`

Det minst alvorlige (mest detaljerte) loggnivået som tas opp i Logs-panet.
Med `pane_level` satt til `"info"` tas for eksempel alle `ERROR`-, `WARN`- og `INFO`-meldinger opp i Logs-panet.
Logs-panet inneholder bare loggmeldinger siden Woggle ble startet. Loggmeldinger som ikke tas opp i Logs-panet, kan fortsatt finnes i loggfilene.

```toml
# Type: string
# Values: "off", "error", "warn", "info", "debug", "trace"
# Default: "info"

[logs]
pane_level = "info"
```

## Filer

Loggfilene får navn etter tidspunktet Woggle ble startet, med [strftime](https://pubs.opengroup.org/onlinepubs/007908799/xsh/strftime.html)-formatet `halloy.%Y-%m-%d-%H-%M-%S.log`. Du finner dem i loggmappen:

* Windows: `%AppData%\Roaming\woggle\logs\`
* macOS: `~/Library/Application Support/woggle/logs` eller `$HOME/.local/share/woggle/logs`
* Linux: `$XDG_DATA_HOME/woggle/logs`, `$HOME/.local/share/woggle/logs` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/data/woggle/logs` (Flatpak)

## `file_level`

Det minst alvorlige (mest detaljerte) loggnivået som tas opp i loggfiler.
Med `file_level` satt til `"debug"` tas for eksempel alle `ERROR`-, `WARN`-, `INFO`- og `DEBUG`-meldinger opp i loggfilen.

> [!WARNING]
> Endringer i file_level krever at programmet startes på nytt.

```toml
# Type: string
# Values: "off", "error", "warn", "info", "debug", "trace"
# Default: "debug"

[logs]
file_level = "debug"
```

## `max_file_count`

Antall loggfiler som beholdes i [loggmappen](#filer).

```toml
# Type: non-negative integer
# Values: any non-negative integer
# Default: 4

[logs]
max_file_count = 0
```

### `file_timestamp`

Tidssonen som brukes for tidsstempler fra Woggle i loggfilene og i filnavnene deres. `"local"` bruker systemets lokale tidssone, og `"utc"` bruker UTC (kan være vanskeligere å lese, men er stabil hvis systemet bytter tidssone).

```toml
# Type: string
# Values: "local", "utc"
# Default: "local"

[logs]
file_timestamp = "utc"
```
