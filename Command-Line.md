# Command Line

## Woggle

Woggle accepts a small set of command-line arguments.

| Argument | Description |
| --- | --- |
| `--version`, `-V` | Print the version and exit. Must be the first argument. |
| URL | Open an IRC or Woggle URL. See [URL Schemes](URL-Schemes). |

There is no `--help`, `-h`, or `-?` flag. Unknown arguments are ignored and Woggle starts normally.

Configuration and data directories are not set via command-line flags. See [Portable Mode](Portable-Mode).

### Examples

```bash
woggle --version
woggle ircs://irc.libera.chat/#woggle
```

## Windows installer

The Windows installer is built with [Inno Setup](https://jrsoftware.org/isinfo.php). Run the installer with `/HELP` or `/?` to list its command-line options.

Common options:

| Argument | Description |
| --- | --- |
| `/SILENT` | Hide the installer wizard, but show the installation progress window. |
| `/VERYSILENT` | Hide the installer wizard and installation progress window. |
| `/DIR="C:\Apps\Woggle"` | Set the installation directory. Use an absolute path. |
| `/TASKS="desktopicon"` | Create a desktop shortcut. |

For the full list, see the [Inno Setup command-line documentation](https://jrsoftware.org/ishelp/index.php?topic=setupcmdline).
