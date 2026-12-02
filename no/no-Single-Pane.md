# Ett enkelt pane

*Oversatt fra [engelsk](no-Single-Pane). Rediger gjerne på GitHub.*

Innstillingene under setter opp Woggle til å ha ett enkelt pane (eller et fast antall panes) i vanlig bruk. Etter at du har tatt dem i bruk, lukker du alle panes unntatt ett. Når du da åpner en annen kanal eller query i sidefeltet, erstatter den bufferen visningen i det eneste panet som er igjen (i stedet for å åpne et nytt pane). Ved behov kan nye panes åpnes fra kontekstmenyen på elementer i sidefeltet (f.eks. høyreklikk på en kanal i sidefeltet og velg «Open in new pane»).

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
