# Kanalövervakning

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Channel-Monitor)

En ruta för att följa alla meddelanden i en samling kanaler (som standard alla kanaler).

## `exclude`

[Uteslutningsvillkor](sv-Inclusion-Exclusion-Conditions) för kanaler som inte
ska visas i kanalövervakningen.

```toml
[channel_monitor]
exclude = { channels = ["#noisy-channel"] }
```

Vill du utesluta en kanal bara på en viss server, använd ett kombinerat villkor.

```toml
[channel_monitor]
exclude = { criteria = [{ server = "libera", channel = "#noisy-channel" }] }
```

## `include`

[Inkluderingsvillkor](sv-Inclusion-Exclusion-Conditions) går före
uteslutningsvillkor. Vill du bara visa vissa kanaler, uteslut allt och
inkludera sedan de kanalerna.

```toml
[channel_monitor]
exclude = "all"
include = { channels = ["#woggle", "##rust"] }
```
