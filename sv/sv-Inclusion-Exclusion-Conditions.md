# Inkluderings- och uteslutningsvillkor

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Inclusion-Exclusion-Conditions)

Inkluderings- och uteslutningsvillkor kan anges som listor med användare, kanaler,
servrar, [typer av servermeddelanden](sv-Buffer#typer)
och/eller kombinerade villkor. Ett kombinerat villkor kan innehålla en användare, kanal,
server och/eller [typ av
servermeddelande](sv-Buffer#typer), men matchar bara om
**alla** matchar. Villkoren är uppfyllda om **något** enskilt villkor
matchar.

Inkluderingsvillkor går före uteslutningsvillkor.

Du kan ange alla villkor genom att sätta värdet till `"all"` eller `"*"`.

## Typer

| **Villkorstyp** | **Beskrivning**                                                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `users`            | En lista med nick. Villkoren gäller meddelanden som skickats av, eller queries med, en användare med något av de angivna nicken. |
| `channels`         | En lista med kanalnamn. Villkoren gäller meddelanden i någon av de angivna kanalerna.                               |
| `servers`          | En lista med servernamn. Villkoren gäller alla meddelanden på någon av de angivna servrarna.                             |
| `server_messages`  | En lista med [typer av servermeddelanden](sv-Buffer#typer). Villkoren gäller servermeddelanden av någon av de angivna typerna. |
| `criteria`         | Varje villkor i listan kan ha `user`, `users`, `channel`, `channels`, `server` och/eller `server_message`. Alla angivna fält måste matcha för att villkoret ska matcha. |

## Exempel

Det här exemplet utesluter alla meddelanden i `#woggle` utom meddelanden från
`GH-Bot`.

```toml
include = { users = ["GH-Bot"] }
exclude = { channels = ["#woggle"] }
```

Det här exemplet utesluter meddelanden från `GH-Bot` och `ChanServ` i `#woggle`.

```toml
exclude = { criteria = [{ channel = "#woggle", user = "GH-Bot" }, { channel = "#woggle", user = "ChanServ" }] }
```

En vanlig TOML-tabell kan göra det mer lättläst, som i det här exemplet som
utesluter notiser för highlights från `GH-Bot` och `ChanServ` i `#woggle`.

```toml
[notifications.highlight.exclude]
criteria = [{ channel = "#woggle", user = "GH-Bot" }, 
            { channel = "#woggle", user = "ChanServ" }]
```

Det här exemplet stänger av olästa-indikatorer i en stökig kanal men visar
fortfarande highlightindikatorer när någon nämner dig. Se
[olästa-indikatorer i sidopanelen](sv-Sidebar#exclude).

```toml
[sidebar.unread_indicator]
exclude = { channels = ["#noisy-channel"] }
```

För att dölja highlightindikatorer också sätter du samma villkor på `highlight_exclude`:

```toml
[sidebar.unread_indicator]
exclude = { channels = ["#noisy-channel"] }
highlight_exclude = { channels = ["#noisy-channel"] }
```

Det här exemplet utesluter meddelanden i `#woggle` bara på servern `libera`.

```toml
exclude = { criteria = [{ channel = "#woggle", server = "libera" }] }
```

Det här exemplet utesluter meddelanden på alla servrar utom `libera`.

```toml
include = { servers = ["libera"] }
exclude = "all"
```
