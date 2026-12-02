<!-- markdownlint-disable MD033 -->

# Tastatur

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Keyboard)

Tilpas tastaturgenveje ved at tilføje et `[keyboard]`-afsnit til din [config.toml](da-Configuration).

```toml
[keyboard]
move_up = ["alt+up", "alt+k"]
move_down = ["alt+down", "alt+j"]
move_left = ["alt+left", "alt+h"]
move_right = ["alt+right", "alt+l"]
quit_application = "alt+q"
command_bar = "noop"
```

Du kan deaktivere en tastebinding ved at sætte den til `"noop"` eller `"none"`. Hver genvej accepterer enten en enkelt tastebindingsstreng eller en liste af tastebindingsstrenge.

## Modifikatorer

Angiv, hvilke modifikatortaster der skal trykkes ned for at udløse handlingen, med disse specielle strenge:

- `shift`: Shift-tasten
- `ctrl`: Control-tasten
- `alt`, `option`, `opt`: Alt-tasten eller Option (macOS)
- `command`, `cmd`: Command/⌘-tasten (macOS) eller Control på Linux/Windows
- `logo`, `super`, `windows`: Windows-tasten (Windows), Command-tasten (macOS), Super-tasten (Linux)

Modifikatorer kan kombineres med et `+`, for eksempel:

```toml
mark_as_read = "shift+command+u"
```

## Handlinger

Herunder er en liste over alle handlinger, der kan tildeles en tast.

| Tast                           | Beskrivelse                         | Standard macOS                                      | Standard andre                                      |
| ------------------------------ | ----------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `move_up`                      | Flytter rudefokus op                 | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>↑</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>↑</kbd>     |
| `move_down`                    | Flytter rudefokus ned               | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>↓</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>↓</kbd>     |
| `move_left`                    | Flytter rudefokus til venstre               | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>←</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>←</kbd>     |
| `move_right`                   | Flytter rudefokus til højre              | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>→</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>→</kbd>     |
| `new_horizontal_buffer`        | Ny vandret buffer               | Ingen                                              | Ingen                                              |
| `new_vertical_buffer`          | Ny lodret buffer                 | Ingen                                              | Ingen                                              |
| `close_buffer`                 | Luk den fokuserede buffer                | <kbd>⌘</kbd> + <kbd>w</kbd>                         | <kbd>ctrl</kbd> + <kbd>w</kbd>                      |
| `maximize_buffer`              | Maksimér den fokuserede buffer             | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>↑</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>↑</kbd>   |
| `restore_buffer`               | Gendan den fokuserede buffer              | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>↓</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>↓</kbd>   |
| `cycle_next_buffer`            | Skift til næste buffer                | <kbd>ctrl</kbd> + <kbd>tab</kbd>                    | <kbd>ctrl</kbd> + <kbd>tab</kbd>                    |
| `cycle_previous_buffer`        | Skift til forrige buffer            | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>tab</kbd> | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>tab</kbd> |
| `cycle_next_unread_buffer`     | Skift til næste buffer                | <kbd>ctrl</kbd> + <kbd>`</kbd>                      | <kbd>ctrl</kbd> + <kbd>`</kbd>                      |
| `cycle_previous_unread_buffer` | Skift til forrige buffer            | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>`</kbd>   | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>`</kbd>   |
| `scroll_up_page`               | Rul bufferen en side op             | <kbd>Fn</kbd> + <kbd>↑</kbd>                        | <kbd>pageup</kbd>                                   |
| `scroll_down_page`             | Rul bufferen en side ned           | <kbd>Fn</kbd> + <kbd>↓</kbd>                        | <kbd>pagedown</kbd>                                 |
| `scroll_to_top`                | Rul til toppen af bufferen             | <kbd>⌘</kbd> + <kbd>↑</kbd>                         | <kbd>ctrl</kbd> + <kbd>↑</kbd>                      |
| `scroll_to_bottom`             | Rul til bunden af bufferen          | <kbd>⌘</kbd> + <kbd>↓</kbd>                         | <kbd>ctrl</kbd> + <kbd>↓</kbd>                      |
| `scroll_to_backlog`            | Rul til backlog-skillelinjen         | <kbd>⌘</kbd> + <kbd>pageup</kbd>                    | <kbd>ctrl</kbd> + <kbd>pageup</kbd>                      |
| `leave_buffer`                 | Forlad kanal eller luk query        | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>w</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>w</kbd>   |
| `mark_as_read`                 | Markér den fokuserede buffer som læst         | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>m</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>m</kbd>   |
| `config_editor_save`           | Gem konfiguration i konfigurationseditoren                 | <kbd>⌘</kbd> + <kbd>s</kbd>                         | <kbd>ctrl</kbd> + <kbd>s</kbd>                      |
| `toggle_nick_list`             | Slå niklisten til/fra                    | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>m</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>m</kbd>     |
| `toggle_topic`                 | Slå emnet til/fra                        | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>t</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>t</kbd>     |
| `toggle_sidebar`               | Slå sidebaren til/fra                      | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>b</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>b</kbd>     |
| `toggle_fullscreen`            | Slå fuldskærm til/fra                   | <kbd>⌘</kbd> + <kbd>ctrl</kbd> + <kbd>f</kbd>       | <kbd>F11</kbd>                                      |
| `command_bar`                  | Slå kommandolinjen til/fra                  | <kbd>⌘</kbd> + <kbd>k</kbd>                         | <kbd>ctrl</kbd> + <kbd>k</kbd>                      |
| `reload_configuration`         | Genindlæs konfigurationsfilen           | <kbd>⌘</kbd> + <kbd>r</kbd>                         | <kbd>ctrl</kbd> + <kbd>r</kbd>                      |
| `file_transfers`               | Slå filoverførselsbufferen til/fra        | <kbd>⌘</kbd> + <kbd>j</kbd>                         | <kbd>ctrl</kbd> + <kbd>j</kbd>                      |
| `logs`                         | Slå logbufferen til/fra                  | <kbd>⌘</kbd> + <kbd>l</kbd>                         | <kbd>ctrl</kbd> + <kbd>l</kbd>                      |
| `theme_editor`                 | Slå temaeditorvinduet til/fra          | <kbd>⌘</kbd> + <kbd>t</kbd>                         | <kbd>ctrl</kbd> + <kbd>t</kbd>                      |
| `highlights`                   | Slå highlights-vinduet til/fra            | <kbd>⌘</kbd> + <kbd>i</kbd>                         | <kbd>ctrl</kbd> + <kbd>i</kbd>                      |
| `search`                       | Slå søgebufferen til/fra                | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>f</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>f</kbd>   |
| `quit_application`             | Afslut Woggle                         | Ingen                                              | Ingen                                              |
| `open_config_editor`           | Slå konfigurationseditorbufferen til/fra         | <kbd>⌘</kbd> + <kbd>,</kbd>                         | <kbd>ctrl</kbd> + <kbd>,</kbd>                      |
| `open_config_file`             | Åbn indstillingsfilen i systemets editor | Ingen                                              | Ingen                                              |
| `show_muted_buffers`           | Vis dæmpede buffere                  | Ingen                                              | Ingen                                              |
| `hide_muted_buffers`           | Skjul dæmpede buffere                  | Ingen                                              | Ingen                                              |
| `focus_up`                     | Flyt fokus op                           | <kbd>ctrl</kbd> + <kbd>↑</kbd>                                              | <kbd>alt</kbd> + <kbd>↑</kbd>                                            |
| `focus_down`                   | Flyt fokus ned                         | <kbd>ctrl</kbd> + <kbd>↓</kbd>                                              | <kbd>alt</kbd> + <kbd>↓</kbd>                                            |
| `focus_left`                   | Flyt fokus til venstre                         | <kbd>ctrl</kbd> + <kbd>←</kbd>                                              | <kbd>alt</kbd> + <kbd>←</kbd>                                            |
| `focus_right`                  | Flyt fokus til højre                        | <kbd>ctrl</kbd> + <kbd>→</kbd>                                              | <kbd>alt</kbd> + <kbd>→</kbd>                                            |
| `focus_activate`               | Aktivér det valgte element               | <kbd>enter</kbd>, <kbd>space</kbd>                                       | <kbd>space</kbd>, <kbd>enter</kbd>                                       |
| `focus_activate_alt`           | Alternativ handling for det valgte element | <kbd>shift</kbd> + <kbd>enter</kbd>, <kbd>shift</kbd> + <kbd>space</kbd> | <kbd>shift</kbd> + <kbd>enter</kbd>, <kbd>shift</kbd> + <kbd>space</kbd> |
| `focus_reply`                  | Svar på den fokuserede besked                | <kbd>r</kbd>                                                             | <kbd>r</kbd>                                                             |
| `focus_react`                  | Tilføj reaktion til den fokuserede besked         | <kbd>=</kbd>                                                             | <kbd>=</kbd>                                                             |
| `focus_redact`                 | Slet den fokuserede besked                  | <kbd>backspace</kbd>                                                     | <kbd>backspace</kbd>                                                     |
