# Pane

*Oversatt fra [engelsk](no-Pane). Rediger gjerne på GitHub.*

Pane-innstillinger

## `restore_on_launch`

Gjenopprett panene som var åpne da Woggle sist ble lukket, når programmet starter.

```toml
# Type: boolean
# Values: true, false
# Default: true

[pane]
restore_on_launch = false
```

## `scrollbar`

Oppsett av rullefeltet.

### `hidden`

Om rullefeltet er skjult.

```toml
# Type: boolean
# Values: true, false
# Default: false

[pane.scrollbar]
hidden = true
```

## `width`

Bredden på rullefeltet.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[pane.scrollbar]
width = 5
```

## `scroller_width`

Bredden på rullehåndtaket i rullefeltet.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 5

[pane.scrollbar]
scroller_width = 5
```

## `split_axis`

Standardaksen som brukes når panet i fokus deles for å lage et nytt pane (altså standardretningen på skillelinjen mellom panes). `"shorter"` sammenligner bredden og høyden på panet for å velge delingsaksen. Hvis bredden er kortest, velges den horisontale aksen, og hvis høyden er kortest, velges den vertikale aksen. `"largest-shorter"` deler det største panet i hovedvinduet med samme metode som `"shorter"`, i stedet for å dele panet i fokus.

```toml
# Type: string
# Values: "horizontal", "largest-shorter", "shorter", "vertical"
# Default: "shorter"

[pane]
split_axis = "vertical"
```

## `gap`

Oppsett av mellomrom og avstand mellom panes.

```toml
[pane.gap]
inner = 4
outer = 4
```

### `inner`

Styrer mellomrommet mellom panes i et pane-rutenett.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 4

[pane.gap]
inner = 4
```

### `outer`

Styrer avstanden rundt ytterkanten av pane-rutenettet.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 8

[pane.gap]
outer = 8
```

## `always_show_title_bar_buttons`

Om knappene i pane-tittellinjer alltid skal vises. Ellers vises de bare når musepekeren er over panet.

```toml
# Type: boolean
# Values: true, false
# Default: false

[pane]
always_show_title_bar_buttons = true
```
