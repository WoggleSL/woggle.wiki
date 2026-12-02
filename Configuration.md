# Configuration

> [!NOTE]
> Woggle uses Halloy's configuration format, so the configuration reference pages on this site come from Halloy and still apply. From v1.2.0 Woggle has its own `woggle` folders, listed below. On first start it copies anything missing from the old `halloy` folders, once, and leaves them alone after that. v1.1.0 and older use the `halloy` folders.

Woggle uses a TOML file for configuration called `config.toml`.  The specification for the configuration file format ([TOML](https://toml.io/)) can be found at [https://toml.io/](https://toml.io/).

A default file is created in the [configuration directory](#directory) when you launch Woggle for the first time.

> [!TIP]
> Most configuration changes can be applied by reloading the configuration file from the sidebar menu, [keyboard shortcut](Keyboard), or the command bar

See the following guides for example configurations:
- [Example Server Configurations](Example-Server-Configurations)
- [Multiple Servers](Multiple-Servers)
- [Connect with soju](Connect-with-soju)
- [Connect with ZNC](Connect-with-ZNC)

## Directory

The location of the configuration directory depends on your system:

* Windows: `%AppData%\woggle`
* macOS: `~/Library/Application Support/woggle` or `$HOME/.config/woggle`
* Linux: `$XDG_CONFIG_HOME/woggle`, `$HOME/.config/woggle` or `$HOME/.var/app/io.github.WoggleSL.Woggle/config/woggle` (Flatpak)

> [!TIP]
> For Flatpak users that want to use the `$HOME` paths for configuration, see
> [Flatpak tips](Flatpak-Tips#configuration-in-home-paths).
