# Konfiguration

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Configuration)

> [!NOTE]
> Woggle använder Halloys konfigurationsformat, så referenssidorna för konfiguration här på wikin kommer från Halloy och gäller fortfarande. Sökvägarna är oförändrade: Woggle läser `config.toml` från samma `halloy`-mappar som listas nedan.

Woggle använder en TOML-fil som heter `config.toml` för konfiguration. Specifikationen för filformatet ([TOML](https://toml.io/)) finns på [https://toml.io/](https://toml.io/).

En standardfil skapas i [konfigurationsmappen](#mapp) första gången du startar Woggle.

> [!TIP]
> De flesta ändringar i konfigurationen kan tas i bruk genom att läsa in konfigurationsfilen igen från sidopanelens meny, med ett [kortkommando](Keyboard) (engelska), eller från kommandoraden

Se de här guiderna för exempel på konfiguration (alla på engelska):
- [Example Server Configurations](Example-Server-Configurations) (engelska)
- [Multiple Servers](Multiple-Servers) (engelska)
- [Connect with soju](Connect-with-soju) (engelska)
- [Connect with ZNC](Connect-with-ZNC) (engelska)

## Mapp

Var konfigurationsmappen ligger beror på ditt system:

* Windows: `%AppData%\halloy`
* macOS: `~/Library/Application Support/halloy` eller `$HOME/.config/halloy`
* Linux: `$XDG_CONFIG_HOME/halloy`, `$HOME/.config/halloy` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/config/halloy` (Flatpak)

> [!TIP]
> Om du använder Flatpak och vill använda `$HOME`-sökvägarna för konfiguration, se
> [Flatpak tips](Flatpak-Tips#configuration-in-home-paths) (engelska).
