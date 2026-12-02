# En enda ruta

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Single-Pane)

Inställningarna nedan gör att Woggle har en enda ruta (eller ett fast antal rutor) i vanlig användning. Efter att du har tillämpat dem stänger du alla rutor utom en. När du sedan öppnar en annan kanal eller query i sidopanelen ersätter den bufferten vyn i den ensamma rutan (i stället för att öppna en ny ruta). När det behövs kan nya rutor öppnas via snabbmenyn på objekt i sidopanelen (t.ex. högerklicka på en kanal i sidopanelen och välj "Open in new pane").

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
