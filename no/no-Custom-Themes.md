# Egne temaer

*Oversatt fra [engelsk](no-Custom-Themes). Rediger gjerne på GitHub.*

For å lage et eget tema for Woggle legger du bare en temafil (med filendelsen `.toml`) i mappen `themes` i [konfigurasjonsmappen](no-Configuration#mappe).

```toml
# Consider we have a theme called "foobar.toml" inside the themes folder.
# Theme is a root key, so it has to be placed before any sections in your config file.

theme = "foobar"
# .. rest of the configuration file.
```

> [!TIP]
> Woggle har en innebygd temaredigerer som gjør det enklere å lage temaer

 Hver `"<color string>"` forventes å være en gyldig hex-farge. Hvis den er ugyldig, eller
 nøkkelen er fjernet, blir fargen gjennomsiktig.

 Hver `<text style>` forventes å være enten en gyldig hex-fargestreng (`"<color
 string>"`), eller en tabell ("`{ color = "<color string>", font_style = "<font style
 string>" }`") med oppføringer for `color` (gyldig hex-fargestreng) og
 `font_style` (gyldig skriftstilstreng; `"normal"`, `"italic"`, `"bold"` eller
 `"italic-bold"`).

 Et eget tema er bygget opp slik:

```toml
[general]
background = "<color string>"
border = "<color string>"
horizontal_rule = "<color string>"
horizontal_rule_text = "<color string>"
scrollbar = "<color string>"
unread_indicator = "<color string>"
highlight_indicator = "<color string>"

[text]
primary = <text style>
secondary = <text style>
tertiary = <text style>
success = <text style>
error = <text style>
warning = <text style>
info = <text style>
debug = <text style>
trace = <text style>

[buttons.primary]
background = "<color string>"
background_hover = "<color string>"
background_selected = "<color string>"
background_selected_hover = "<color string>"
border_active = "<color string>"

[buttons.secondary]
background = "<color string>"
background_hover = "<color string>"
background_selected = "<color string>"
background_selected_hover = "<color string>"
border_active = "<color string>"

[buffer]
action = <text style>
background = "<color string>"
background_text_input = "<color string>"
background_title_bar = "<color string>"
border = "<color string>"
border_selected = "<color string>"
code = <text style>
focus_border = "<color string>"
focus_background = "<color string>"
highlight = "<color string>"
nickname = <text style>
nickname_offline = <text style>
self_message = <text style>
selection = "<color string>"
timestamp = <text style>
topic = <text style>
url = <text style>
backlog_rule = "<color string>"
backlog_rule_text = "<color string>"
date_rule = "<color string>"
date_rule_text = "<color string>"

[buffer.server_messages]
# Set below if you want to have a unique color for each.
# Otherwise simply set `default` to use that for all server messages.
#
# away = <text style>
# change_host = <text style>
# change_mode = <text style>
# change_nick = <text style>
# change_topic = <text style>
# invite = <text style>
# join = <text style>
# join_topic = <text style>
# kick = <text style>
# part = <text style>
# quit = <text style>
# request_topic = <text style>
# monitored_online = <text style>
# monitored_offline = <text style>
# standard_reply_fail = <text style>
# standard_reply_warn = <text style>
# standard_reply_note = <text style>
# wallops = <text style>
default = <text style>

[formatting]
# Set below if you want override the default color used in formatted messages.
#
# white = "<color string>"
# black = "<color string>"
# blue = "<color string>"
# green = "<color string>"
# red = "<color string>"
# brown = "<color string>"
# magenta = "<color string>"
# orange = "<color string>"
# yellow = "<color string>"
# lightgreen = "<color string>"
# cyan = "<color string>"
# lightcyan = "<color string>"
# lightblue = "<color string>"
# pink = "<color string>"
# grey = "<color string>"
# lightgrey = "<color string>"
```

Mer informasjon om formateringsfarger finner du i [guiden om tekstformatering](no-Text-Formatting).

> [!NOTE]
> TOML-filen for standardtemaet Ferra kan ses [på GitHub](https://github.com/squidowl/woggle/blob/main/assets/themes/ferra.toml).

## Base16

Fargeskjema-rammeverket [base16](https://github.com/chriskempson/base16)
har hundrevis av fargeskjemaer bygget med 16 farger. Disse fargeskjemaene
er kompilert for Woggle i repoet
[`4e554c4c/base16-halloy`](https://github.com/4e554c4c/base16-halloy).

For å bruke disse temaene laster du ned `themes.tar.gz` fra
[nyeste utgivelse](https://github.com/4e554c4c/base16-halloy/releases/latest)
og pakker den ut i mappen `themes` i Woggles konfigurasjonsmappe. Deretter kan
du slå på temaene enkeltvis i `config.toml`.

### Eksempel

```toml
# Static
theme = "base16-gruvbox-dark-hard"
```
