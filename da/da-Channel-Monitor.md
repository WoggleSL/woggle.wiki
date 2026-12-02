# Kanalovervågning

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Channel-Monitor)

En rude til overvågning af alle beskeder i en samling kanaler (som standard alle kanaler).

## `exclude`

[Eksklusionsbetingelser](da-Inclusion-Exclusion-Conditions) for kanaler, som ikke
vises i kanalovervågningen.

```toml
[channel_monitor]
exclude = { channels = ["#noisy-channel"] }
```

Hvis du kun vil udelukke en kanal på en bestemt server, så brug et kombineret kriterium.

```toml
[channel_monitor]
exclude = { criteria = [{ server = "libera", channel = "#noisy-channel" }] }
```

## `include`

[Inklusionsbetingelser](da-Inclusion-Exclusion-Conditions) har forrang over
eksklusionsbetingelser. Hvis du kun vil vise udvalgte kanaler, så udeluk alt
og inkludér derefter de kanaler.

```toml
[channel_monitor]
exclude = "all"
include = { channels = ["#woggle", "##rust"] }
```
