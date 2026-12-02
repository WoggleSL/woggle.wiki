<!-- markdownlint-disable MD033 -->

# Tastatur

*Oversatt fra [engelsk](no-Keyboard). Rediger gjerne på GitHub.*

Tilpass hurtigtaster ved å legge til en `[keyboard]`-seksjon i [config.toml](no-Configuration).

```toml
[keyboard]
move_up = ["alt+up", "alt+k"]
move_down = ["alt+down", "alt+j"]
move_left = ["alt+left", "alt+h"]
move_right = ["alt+right", "alt+l"]
quit_application = "alt+q"
command_bar = "noop"
```

Du kan slå av en hurtigtast ved å sette den til `"noop"` eller `"none"`. Hver hurtigtast godtar enten én enkelt tastestreng eller en liste med tastestrenger.

## Modifikatorer

Angi hvilke modifikatortaster som må trykkes for å utføre handlingen, med disse spesialstrengene:

- `shift`: Shift-tasten
- `ctrl`: Control-tasten
- `alt`, `option`, `opt`: Alt-tasten, eller Option (macOS)
- `command`, `cmd`: Command/⌘-tasten (macOS) eller Control på Linux/Windows
- `logo`, `super`, `windows`: Windows-tasten (Windows), Command-tasten (macOS), Super-tasten (Linux)

Modifikatorer kan kombineres med `+`, for eksempel:

```toml
mark_as_read = "shift+command+u"
```

## Handlinger

Under er en liste over alle handlinger som kan tilordnes taster.

| Nøkkel                         | Beskrivelse                         | Standard macOS                                      | Standard andre                                      |
| ------------------------------ | ----------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `move_up`                      | Flytter pane-fokus opp              | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>↑</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>↑</kbd>     |
| `move_down`                    | Flytter pane-fokus ned              | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>↓</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>↓</kbd>     |
| `move_left`                    | Flytter pane-fokus til venstre      | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>←</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>←</kbd>     |
| `move_right`                   | Flytter pane-fokus til høyre        | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>→</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>→</kbd>     |
| `new_horizontal_buffer`        | Ny horisontal buffer                | Ingen                                               | Ingen                                               |
| `new_vertical_buffer`          | Ny vertikal buffer                  | Ingen                                               | Ingen                                               |
| `close_buffer`                 | Lukk bufferen i fokus               | <kbd>⌘</kbd> + <kbd>w</kbd>                         | <kbd>ctrl</kbd> + <kbd>w</kbd>                      |
| `maximize_buffer`              | Maksimer bufferen i fokus           | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>↑</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>↑</kbd>   |
| `restore_buffer`               | Gjenopprett bufferen i fokus        | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>↓</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>↓</kbd>   |
| `cycle_next_buffer`            | Bytt til neste buffer               | <kbd>ctrl</kbd> + <kbd>tab</kbd>                    | <kbd>ctrl</kbd> + <kbd>tab</kbd>                    |
| `cycle_previous_buffer`        | Bytt til forrige buffer             | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>tab</kbd> | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>tab</kbd> |
| `cycle_next_unread_buffer`     | Bytt til neste buffer               | <kbd>ctrl</kbd> + <kbd>`</kbd>                      | <kbd>ctrl</kbd> + <kbd>`</kbd>                      |
| `cycle_previous_unread_buffer` | Bytt til forrige buffer             | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>`</kbd>   | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>`</kbd>   |
| `scroll_up_page`               | Rull bufferen opp en side           | <kbd>Fn</kbd> + <kbd>↑</kbd>                        | <kbd>pageup</kbd>                                   |
| `scroll_down_page`             | Rull bufferen ned en side           | <kbd>Fn</kbd> + <kbd>↓</kbd>                        | <kbd>pagedown</kbd>                                 |
| `scroll_to_top`                | Rull til toppen av bufferen         | <kbd>⌘</kbd> + <kbd>↑</kbd>                         | <kbd>ctrl</kbd> + <kbd>↑</kbd>                      |
| `scroll_to_bottom`             | Rull til bunnen av bufferen         | <kbd>⌘</kbd> + <kbd>↓</kbd>                         | <kbd>ctrl</kbd> + <kbd>↓</kbd>                      |
| `scroll_to_backlog`            | Rull til skillelinjen for historikk | <kbd>⌘</kbd> + <kbd>pageup</kbd>                    | <kbd>ctrl</kbd> + <kbd>pageup</kbd>                      |
| `leave_buffer`                 | Forlat kanal eller lukk query       | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>w</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>w</kbd>   |
| `mark_as_read`                 | Marker bufferen i fokus som lest    | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>m</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>m</kbd>   |
| `config_editor_save`           | Lagre konfigurasjonen i konfigurasjonsredigereren | <kbd>⌘</kbd> + <kbd>s</kbd>           | <kbd>ctrl</kbd> + <kbd>s</kbd>                      |
| `toggle_nick_list`             | Vis/skjul nikklisten                | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>m</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>m</kbd>     |
| `toggle_topic`                 | Vis/skjul emnet (topic)             | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>t</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>t</kbd>     |
| `toggle_sidebar`               | Vis/skjul sidefeltet                | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>b</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>b</kbd>     |
| `toggle_fullscreen`            | Slå fullskjerm av/på                | <kbd>⌘</kbd> + <kbd>ctrl</kbd> + <kbd>f</kbd>       | <kbd>F11</kbd>                                      |
| `command_bar`                  | Vis/skjul kommandolinjen (command bar) | <kbd>⌘</kbd> + <kbd>k</kbd>                      | <kbd>ctrl</kbd> + <kbd>k</kbd>                      |
| `reload_configuration`         | Last konfigurasjonsfilen på nytt    | <kbd>⌘</kbd> + <kbd>r</kbd>                         | <kbd>ctrl</kbd> + <kbd>r</kbd>                      |
| `file_transfers`               | Vis/skjul File Transfers-bufferen   | <kbd>⌘</kbd> + <kbd>j</kbd>                         | <kbd>ctrl</kbd> + <kbd>j</kbd>                      |
| `logs`                         | Vis/skjul Logs-bufferen             | <kbd>⌘</kbd> + <kbd>l</kbd>                         | <kbd>ctrl</kbd> + <kbd>l</kbd>                      |
| `theme_editor`                 | Vis/skjul temaredigerer-vinduet     | <kbd>⌘</kbd> + <kbd>t</kbd>                         | <kbd>ctrl</kbd> + <kbd>t</kbd>                      |
| `highlights`                   | Vis/skjul Highlights-vinduet        | <kbd>⌘</kbd> + <kbd>i</kbd>                         | <kbd>ctrl</kbd> + <kbd>i</kbd>                      |
| `search`                       | Vis/skjul Search-bufferen           | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>f</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>f</kbd>   |
| `quit_application`             | Avslutt Woggle                      | Ingen                                               | Ingen                                               |
| `open_config_editor`           | Vis/skjul Config Editor-bufferen    | <kbd>⌘</kbd> + <kbd>,</kbd>                         | <kbd>ctrl</kbd> + <kbd>,</kbd>                      |
| `open_config_file`             | Åpne innstillingsfilen i systemets redigeringsprogram | Ingen                             | Ingen                                               |
| `show_muted_buffers`           | Vis dempede buffere                 | Ingen                                               | Ingen                                               |
| `hide_muted_buffers`           | Skjul dempede buffere               | Ingen                                               | Ingen                                               |
| `focus_up`                     | Flytt fokus opp                         | <kbd>ctrl</kbd> + <kbd>↑</kbd>                                              | <kbd>alt</kbd> + <kbd>↑</kbd>                                            |
| `focus_down`                   | Flytt fokus ned                         | <kbd>ctrl</kbd> + <kbd>↓</kbd>                                              | <kbd>alt</kbd> + <kbd>↓</kbd>                                            |
| `focus_left`                   | Flytt fokus til venstre                 | <kbd>ctrl</kbd> + <kbd>←</kbd>                                              | <kbd>alt</kbd> + <kbd>←</kbd>                                            |
| `focus_right`                  | Flytt fokus til høyre                   | <kbd>ctrl</kbd> + <kbd>→</kbd>                                              | <kbd>alt</kbd> + <kbd>→</kbd>                                            |
| `focus_activate`               | Aktiver det valgte elementet            | <kbd>enter</kbd>, <kbd>space</kbd>                                       | <kbd>space</kbd>, <kbd>enter</kbd>                                       |
| `focus_activate_alt`           | Alternativ handling for det valgte elementet | <kbd>shift</kbd> + <kbd>enter</kbd>, <kbd>shift</kbd> + <kbd>space</kbd> | <kbd>shift</kbd> + <kbd>enter</kbd>, <kbd>shift</kbd> + <kbd>space</kbd> |
| `focus_reply`                  | Svar på meldingen i fokus               | <kbd>r</kbd>                                                             | <kbd>r</kbd>                                                             |
| `focus_react`                  | Legg til en reaksjon på meldingen i fokus | <kbd>=</kbd>                                                           | <kbd>=</kbd>                                                             |
| `focus_redact`                 | Rediger bort (redact) meldingen i fokus | <kbd>backspace</kbd>                                                     | <kbd>backspace</kbd>                                                     |
