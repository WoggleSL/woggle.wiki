# Runtime

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Runtime)

Grafikindstillinger for kørselsmiljøet.

## `backend`

Vælg grafikbackend.

```toml
# Type: string or object
# Values: "best", "hardware", "software"
# Default: "best"

[runtime]
backend = "best"
```

`"hardware"` bruger din GPU, mens `"software"` er noget langsommere end
hardwarebaserede backends, men mere kompatibel.

Hardwarebackenden kan konfigureres til at anmode om en bestemt grafik-API:

```toml
# Type: object
# Values: "best", "vulkan", "metal", "directx12", "opengl", "webgpu"

[runtime]
backend = { hardware = "best" }
```

## `power_preference`

Angiv en strømpræference for at påvirke, hvilken grafikbackend der vælges.

```toml
# Type: string
# Values: "none", "low-power", "high-performance"
# Default: "none"

[runtime]
power_preference = "high-performance"
```

## `vsync`

Om billeder synkroniseres med din skærms opdateringsfrekvens.

```toml
# Type: boolean
# Values: true, false
# Default: true

[runtime]
vsync = true
```

## `antialiasing`

Om anti-aliasing skal aktiveres i rendereren for primitiver.

```toml
# Type: boolean
# Values: true, false
# Default: false

[runtime]
antialiasing = false
```

## `metrics_hinting`

Om metrics hinting skal aktiveres ved tegning af visse widgets.  Kan forbedre læsbarheden af mindre tekst på skærme med lav DPI og klarheden af widgets, der tegner tynde linjer.

```toml
# Type: boolean
# Values: true, false
# Default: true

[runtime]
metrics_hinting = false
```
