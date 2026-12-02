# Uninstalling Woggle

## Remove the program

- Linux: delete the `woggle` binary (and `woggle.png`) from where you unpacked it. If you used the ScoutLink installer, remove what it installed.
- Windows: delete `woggle.exe` and `woggle.ico`.

## Remove data

From v1.2.0 Woggle keeps everything in its own `woggle` folders, so deleting them doesn't touch Halloy. v1.1.0 and older shared the `halloy` folders with Halloy: if you also use Halloy, only delete the files that belong to Woggle there.

### History, logs and other state data

* Windows: `%AppData%\Roaming\woggle`
* Linux: `$XDG_DATA_HOME/woggle` or `$HOME/.local/share/woggle`

### Configuration and themes

Configuration (including your flag list additions in `flags/`), sounds and themes:

* Windows: `%AppData%\woggle`
* Linux: `$XDG_CONFIG_HOME/woggle` or `$HOME/.config/woggle`
