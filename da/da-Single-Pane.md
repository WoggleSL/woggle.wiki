# Enkelt rude

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Single-Pane)

Indstillingerne nedenfor konfigurerer Woggle til at have én rude (eller et fast antal ruder) i almindelig brug.  Når du har anvendt dem, så luk alle ruder undtagen én.  Når du derefter aktiverer en anden kanal eller query i sidebaren, erstatter den buffer visningen i den eneste tilbageværende rude (i stedet for at åbne en ny rude).  Når det er nødvendigt, kan nye ruder åbnes via kontekstmenuen på elementer i sidebaren (f.eks. højreklik på en kanal i sidebaren og vælg «Open in new pane»).

```toml
[actions.buffer]
click_channel_name = "replace-pane"
click_highlight = "replace-pane"
click_nickname = "replace-pane"
join_channel = "replace-pane"
open_internal = "replace-pane"
message_channel = "replace-pane"
message_user = "replace-pane"

[actions.sidebar]
buffer = "replace-pane"
```
