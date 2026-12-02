<!-- markdownlint-disable MD033 -->

# Tangentbord

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Keyboard)

Anpassa kortkommandon genom att lägga till en `[keyboard]`-sektion i din [config.toml](sv-Configuration).

```toml
[keyboard]
move_up = ["alt+up", "alt+k"]
move_down = ["alt+down", "alt+j"]
move_left = ["alt+left", "alt+h"]
move_right = ["alt+right", "alt+l"]
quit_application = "alt+q"
command_bar = "noop"
```

Du kan stänga av ett kortkommando genom att sätta det till `"noop"` eller `"none"`. Varje kortkommando tar emot antingen en enskild sträng eller en lista med strängar.

## Modifierare

Ange vilka modifierartangenter som måste hållas nere för att utföra åtgärden med de här specialsträngarna:

- `shift`: Shift-tangenten
- `ctrl`: Control-tangenten
- `alt`, `option`, `opt`: Alt-tangenten, eller Option (macOS)
- `command`, `cmd`: Command/⌘-tangenten (macOS) eller Control i Linux/Windows
- `logo`, `super`, `windows`: Windows-tangenten (Windows), Command-tangenten (macOS), Super-tangenten (Linux)

Modifierare kan kombineras med `+`, till exempel:

```toml
mark_as_read = "shift+command+u"
```

## Åtgärder

Här är en lista över alla åtgärder som kan kopplas till tangenter.

| Nyckel                         | Beskrivning                         | Standard macOS                                      | Standard övriga                                     |
| ------------------------------ | ----------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `move_up`                      | Flyttar fokus till rutan ovanför    | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>↑</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>↑</kbd>     |
| `move_down`                    | Flyttar fokus till rutan nedanför   | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>↓</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>↓</kbd>     |
| `move_left`                    | Flyttar fokus till rutan till vänster | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>←</kbd>        | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>←</kbd>     |
| `move_right`                   | Flyttar fokus till rutan till höger | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>→</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>→</kbd>     |
| `new_horizontal_buffer`        | Ny vågrät buffert                   | Ingen                                               | Ingen                                               |
| `new_vertical_buffer`          | Ny lodrät buffert                   | Ingen                                               | Ingen                                               |
| `close_buffer`                 | Stäng fokuserad buffert             | <kbd>⌘</kbd> + <kbd>w</kbd>                         | <kbd>ctrl</kbd> + <kbd>w</kbd>                      |
| `maximize_buffer`              | Maximera fokuserad buffert          | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>↑</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>↑</kbd>   |
| `restore_buffer`               | Återställ fokuserad buffert         | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>↓</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>↓</kbd>   |
| `cycle_next_buffer`            | Gå till nästa buffert               | <kbd>ctrl</kbd> + <kbd>tab</kbd>                    | <kbd>ctrl</kbd> + <kbd>tab</kbd>                    |
| `cycle_previous_buffer`        | Gå till föregående buffert          | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>tab</kbd> | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>tab</kbd> |
| `cycle_next_unread_buffer`     | Gå till nästa buffert               | <kbd>ctrl</kbd> + <kbd>`</kbd>                      | <kbd>ctrl</kbd> + <kbd>`</kbd>                      |
| `cycle_previous_unread_buffer` | Gå till föregående buffert          | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>`</kbd>   | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>`</kbd>   |
| `scroll_up_page`               | Rulla bufferten upp en sida         | <kbd>Fn</kbd> + <kbd>↑</kbd>                        | <kbd>pageup</kbd>                                   |
| `scroll_down_page`             | Rulla bufferten ner en sida         | <kbd>Fn</kbd> + <kbd>↓</kbd>                        | <kbd>pagedown</kbd>                                 |
| `scroll_to_top`                | Rulla till början av bufferten      | <kbd>⌘</kbd> + <kbd>↑</kbd>                         | <kbd>ctrl</kbd> + <kbd>↑</kbd>                      |
| `scroll_to_bottom`             | Rulla till slutet av bufferten      | <kbd>⌘</kbd> + <kbd>↓</kbd>                         | <kbd>ctrl</kbd> + <kbd>↓</kbd>                      |
| `scroll_to_backlog`            | Rulla till avgränsaren för historik | <kbd>⌘</kbd> + <kbd>pageup</kbd>                    | <kbd>ctrl</kbd> + <kbd>pageup</kbd>                      |
| `leave_buffer`                 | Lämna kanal eller stäng query       | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>w</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>w</kbd>   |
| `mark_as_read`                 | Markera fokuserad buffert som läst  | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>m</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>m</kbd>   |
| `config_editor_save`           | Spara konfigurationen i konfigurationseditorn | <kbd>⌘</kbd> + <kbd>s</kbd>               | <kbd>ctrl</kbd> + <kbd>s</kbd>                      |
| `toggle_nick_list`             | Visa eller dölj nicklistan          | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>m</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>m</kbd>     |
| `toggle_topic`                 | Visa eller dölj ämnet               | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>t</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>t</kbd>     |
| `toggle_sidebar`               | Visa eller dölj sidopanelen         | <kbd>⌘</kbd> + <kbd>⌥</kbd> + <kbd>b</kbd>          | <kbd>ctrl</kbd> + <kbd>alt</kbd> + <kbd>b</kbd>     |
| `toggle_fullscreen`            | Helskärm på eller av                | <kbd>⌘</kbd> + <kbd>ctrl</kbd> + <kbd>f</kbd>       | <kbd>F11</kbd>                                      |
| `command_bar`                  | Visa eller dölj kommandoraden       | <kbd>⌘</kbd> + <kbd>k</kbd>                         | <kbd>ctrl</kbd> + <kbd>k</kbd>                      |
| `reload_configuration`         | Läs in konfigurationsfilen igen     | <kbd>⌘</kbd> + <kbd>r</kbd>                         | <kbd>ctrl</kbd> + <kbd>r</kbd>                      |
| `file_transfers`               | Visa eller dölj bufferten Filöverföringar | <kbd>⌘</kbd> + <kbd>j</kbd>                   | <kbd>ctrl</kbd> + <kbd>j</kbd>                      |
| `logs`                         | Visa eller dölj bufferten Loggar    | <kbd>⌘</kbd> + <kbd>l</kbd>                         | <kbd>ctrl</kbd> + <kbd>l</kbd>                      |
| `theme_editor`                 | Visa eller dölj temaeditorn         | <kbd>⌘</kbd> + <kbd>t</kbd>                         | <kbd>ctrl</kbd> + <kbd>t</kbd>                      |
| `highlights`                   | Visa eller dölj Highlights-fönstret | <kbd>⌘</kbd> + <kbd>i</kbd>                         | <kbd>ctrl</kbd> + <kbd>i</kbd>                      |
| `search`                       | Visa eller dölj sökbufferten        | <kbd>⌘</kbd> + <kbd>shift</kbd> + <kbd>f</kbd>      | <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>f</kbd>   |
| `quit_application`             | Avsluta Woggle                      | Ingen                                               | Ingen                                               |
| `open_config_editor`           | Visa eller dölj konfigurationseditorn | <kbd>⌘</kbd> + <kbd>,</kbd>                       | <kbd>ctrl</kbd> + <kbd>,</kbd>                      |
| `open_config_file`             | Öppna inställningsfilen i systemets editor | Ingen                                        | Ingen                                               |
| `show_muted_buffers`           | Visa tystade buffertar              | Ingen                                               | Ingen                                               |
| `hide_muted_buffers`           | Dölj tystade buffertar              | Ingen                                               | Ingen                                               |
| `focus_up`                     | Flytta fokus uppåt                      | <kbd>ctrl</kbd> + <kbd>↑</kbd>                                              | <kbd>alt</kbd> + <kbd>↑</kbd>                                            |
| `focus_down`                   | Flytta fokus nedåt                      | <kbd>ctrl</kbd> + <kbd>↓</kbd>                                              | <kbd>alt</kbd> + <kbd>↓</kbd>                                            |
| `focus_left`                   | Flytta fokus åt vänster                 | <kbd>ctrl</kbd> + <kbd>←</kbd>                                              | <kbd>alt</kbd> + <kbd>←</kbd>                                            |
| `focus_right`                  | Flytta fokus åt höger                   | <kbd>ctrl</kbd> + <kbd>→</kbd>                                              | <kbd>alt</kbd> + <kbd>→</kbd>                                            |
| `focus_activate`               | Aktivera markerat element               | <kbd>enter</kbd>, <kbd>space</kbd>                                       | <kbd>space</kbd>, <kbd>enter</kbd>                                       |
| `focus_activate_alt`           | Alternativ åtgärd för markerat element  | <kbd>shift</kbd> + <kbd>enter</kbd>, <kbd>shift</kbd> + <kbd>space</kbd> | <kbd>shift</kbd> + <kbd>enter</kbd>, <kbd>shift</kbd> + <kbd>space</kbd> |
| `focus_reply`                  | Svara på fokuserat meddelande           | <kbd>r</kbd>                                                             | <kbd>r</kbd>                                                             |
| `focus_react`                  | Lägg till reaktion på fokuserat meddelande | <kbd>=</kbd>                                                          | <kbd>=</kbd>                                                             |
| `focus_redact`                 | Redigera bort fokuserat meddelande      | <kbd>backspace</kbd>                                                     | <kbd>backspace</kbd>                                                     |
