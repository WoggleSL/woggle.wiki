# Runtime

*Oversatt fra [engelsk](no-Runtime). Rediger gjerne på GitHub.*

Grafikkinnstillinger for kjøretid.

## `backend`

Velg grafikkbackend.

```toml
# Type: string or object
# Values: "best", "hardware", "software"
# Default: "best"

[runtime]
backend = "best"
```

`"hardware"` bruker GPU-en din, mens `"software"` er ganske mye tregere enn
maskinvarebaserte backender, men mer kompatibel.

Maskinvarebackenden kan settes opp til å be om et bestemt grafikk-API:

```toml
# Type: object
# Values: "best", "vulkan", "metal", "directx12", "opengl", "webgpu"

[runtime]
backend = { hardware = "best" }
```

## `power_preference`

Angi en strømpreferanse som påvirker hvilken grafikkbackend som velges.

```toml
# Type: string
# Values: "none", "low-power", "high-performance"
# Default: "none"

[runtime]
power_preference = "high-performance"
```

## `vsync`

Om bildene synkroniseres med skjermens oppdateringsfrekvens.

```toml
# Type: boolean
# Values: true, false
# Default: true

[runtime]
vsync = true
```

## `antialiasing`

Om kantutjevning (antialiasing) skal brukes i rendereren for primitiver.

```toml
# Type: boolean
# Values: true, false
# Default: false

[runtime]
antialiasing = false
```

## `metrics_hinting`

Om metrics hinting skal brukes når enkelte widgets tegnes. Kan gjøre mindre tekst lettere å lese på skjermer med lav DPI, og widgets med tynne linjer tydeligere.

```toml
# Type: boolean
# Values: true, false
# Default: true

[runtime]
metrics_hinting = false
```
