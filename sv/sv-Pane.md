# Ruta

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Pane)

Rutinställningar

## `restore_on_launch`

Återställ de rutor som var öppna när Woggle stängdes senast när programmet startas.

```toml
# Type: boolean
# Values: true, false
# Default: true

[pane]
restore_on_launch = false
```

## `scrollbar`

Konfiguration av rullningslisten.

### `hidden`

Om rullningslisten är dold.

```toml
# Type: boolean
# Values: true, false
# Default: false

[pane.scrollbar]
hidden = true
```

## `width`

Rullningslistens bredd.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[pane.scrollbar]
width = 5
```

## `scroller_width`

Bredden på rullningslistens skjutreglage.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[pane.scrollbar]
scroller_width = 5
```

## `split_axis`

Standardaxel som används när den fokuserade rutan delas för att skapa en ny ruta (alltså standardriktningen på avdelaren mellan rutor). `"shorter"` jämför rutans bredd och höjd för att välja delningsaxel: är bredden kortast väljs den vågräta axeln, och är höjden kortast väljs den lodräta axeln. `"largest-shorter"` delar den största rutan i huvudfönstret med samma metod som `"shorter"`, i stället för att dela den fokuserade rutan.

```toml
# Type: string
# Values: "horizontal", "largest-shorter", "shorter", "vertical"
# Default: "shorter"

[pane]
split_axis = "vertical"
```

## `gap`

Konfiguration av avstånd och utfyllnad mellan rutor.

```toml
[pane.gap]
inner = 4
outer = 4
```

### `inner`

Styr avståndet mellan rutor i rutnätet.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 4

[pane.gap]
inner = 4
```

### `outer`

Styr utfyllnaden runt rutnätets ytterkant.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 8

[pane.gap]
outer = 8
```

## `always_show_title_bar_buttons`

Om knapparna i rutornas titelrader alltid ska visas. Annars syns de bara när muspekaren är över rutan.

```toml
# Type: boolean
# Values: true, false
# Default: false

[pane]
always_show_title_bar_buttons = true
```
