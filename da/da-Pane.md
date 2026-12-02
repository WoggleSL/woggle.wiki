# Rude

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Pane)

Rudeindstillinger

## `restore_on_launch`

Gendan de ruder, der var åbne, da Woggle sidst blev lukket, når programmet startes.

```toml
# Type: boolean
# Values: true, false
# Default: true

[pane]
restore_on_launch = false
```

## `scrollbar`

Konfiguration af rullebjælken.

### `hidden`

Om rullebjælken er skjult.

```toml
# Type: boolean
# Values: true, false
# Default: false

[pane.scrollbar]
hidden = true
```

## `width`

Rullebjælkens bredde.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[pane.scrollbar]
width = 5
```

## `scroller_width`

Bredden på rullebjælkens skyder.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[pane.scrollbar]
scroller_width = 5
```

## `split_axis`

Standardakse, der bruges, når den fokuserede rude deles for at oprette en ny rude (dvs. standardretningen på skillelinjen mellem ruder).  `"shorter"` sammenligner rudens bredde og højde for at vælge delingsaksen;  hvis bredden er kortest, vælges den vandrette akse, og hvis højden er kortest, vælges den lodrette akse.  `"largest-shorter"` deler den største rude i hovedvinduet efter samme metode som `"shorter"` i stedet for at dele den fokuserede rude.

```toml
# Type: string
# Values: "horizontal", "largest-shorter", "shorter", "vertical"
# Default: "shorter"

[pane]
split_axis = "vertical"
```

## `gap`

Konfiguration af afstand og polstring mellem ruder.

```toml
[pane.gap]
inner = 4
outer = 4
```

### `inner`

Styrer afstanden mellem ruder i rudegitteret.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 4

[pane.gap]
inner = 4
```

### `outer`

Styrer polstringen omkring rudegitterets yderkant.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 8

[pane.gap]
outer = 8
```

## `always_show_title_bar_buttons`

Om knapperne i rudernes titellinjer altid skal vises; ellers er titellinjens knapper kun synlige, når musen er over ruden.

```toml
# Type: boolean
# Values: true, false
# Default: false

[pane]
always_show_title_bar_buttons = true
```
