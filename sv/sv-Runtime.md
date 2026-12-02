# Körtid

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Runtime)

Grafikinställningar vid körning.

## `backend`

Välj grafikbackend.

```toml
# Type: string or object
# Values: "best", "hardware", "software"
# Default: "best"

[runtime]
backend = "best"
```

`"hardware"` använder ditt grafikkort, medan `"software"` är ganska mycket långsammare än
hårdvarubaserade backends men mer kompatibel.

Hårdvarubackenden kan ställas in för att begära ett visst grafik-API:

```toml
# Type: object
# Values: "best", "vulkan", "metal", "directx12", "opengl", "webgpu"

[runtime]
backend = { hardware = "best" }
```

## `power_preference`

Ange en strömpreferens som påverkar vilken grafikbackend som väljs.

```toml
# Type: string
# Values: "none", "low-power", "high-performance"
# Default: "none"

[runtime]
power_preference = "high-performance"
```

## `vsync`

Om bildrutorna synkroniseras med skärmens uppdateringsfrekvens.

```toml
# Type: boolean
# Values: true, false
# Default: true

[runtime]
vsync = true
```

## `antialiasing`

Om kantutjämning ska användas när primitiver ritas.

```toml
# Type: boolean
# Values: true, false
# Default: false

[runtime]
antialiasing = false
```

## `metrics_hinting`

Om metrics hinting ska användas när vissa widgets ritas. Kan göra mindre text lättare att läsa på skärmar med låg DPI och göra widgets med tunna linjer tydligare.

```toml
# Type: boolean
# Values: true, false
# Default: true

[runtime]
metrics_hinting = false
```
