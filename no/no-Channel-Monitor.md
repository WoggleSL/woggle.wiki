# Kanalmonitor

*Oversatt fra [engelsk](no-Channel-Monitor). Rediger gjerne på GitHub.*

Et pane for å følge med på alle meldinger i en samling kanaler (som standard alle kanaler).

## `exclude`

[Ekskluderingsbetingelser](no-Inclusion-Exclusion-Conditions) for kanaler som
ikke skal vises i kanalmonitoren.

```toml
[channel_monitor]
exclude = { channels = ["#noisy-channel"] }
```

For å ekskludere en kanal bare på en bestemt server, bruker du et kombinert kriterium.

```toml
[channel_monitor]
exclude = { criteria = [{ server = "libera", channel = "#noisy-channel" }] }
```

## `include`

[Inkluderingsbetingelser](no-Inclusion-Exclusion-Conditions) har forrang over
ekskluderingsbetingelser. For å vise bare utvalgte kanaler ekskluderer du alt og
inkluderer deretter de kanalene.

```toml
[channel_monitor]
exclude = "all"
include = { channels = ["#woggle", "##rust"] }
```
