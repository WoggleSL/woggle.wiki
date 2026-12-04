# Konfiguration

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Configuration)

> [!NOTE]
> Woggle använder Halloys konfigurationsformat, så referenssidorna för konfiguration här på wikin kommer från Halloy och gäller fortfarande. Från v2.0.0 har Woggle egna `woggle`-mappar, som listas nedan. Vid första starten kopieras det som saknas från de gamla `halloy`-mapparna, en gång, och sedan rör Woggle dem inte. v1.1.0 och äldre använder `halloy`-mapparna.

Woggle använder en TOML-fil som heter `config.toml` för konfiguration. Specifikationen för filformatet ([TOML](https://toml.io/)) finns på [https://toml.io/](https://toml.io/).

En standardfil skapas i [konfigurationsmappen](#mapp) första gången du startar Woggle.

> [!TIP]
> De flesta ändringar i konfigurationen kan tas i bruk genom att läsa in konfigurationsfilen igen från sidopanelens meny, med ett [kortkommando](sv-Keyboard), eller från kommandoraden

Se de här guiderna för exempel på konfiguration (alla på engelska):
- [Example Server Configurations](sv-Example-Server-Configurations)
- [Multiple Servers](sv-Multiple-Servers)
- [Connect with soju](sv-Connect-with-soju)
- [Connect with ZNC](sv-Connect-with-ZNC)

## Mapp

Var konfigurationsmappen ligger beror på ditt system:

* Windows: `%AppData%\woggle`
* macOS: `~/Library/Application Support/woggle` eller `$HOME/.config/woggle`
* Linux: `$XDG_CONFIG_HOME/woggle`, `$HOME/.config/woggle` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/config/woggle` (Flatpak)

> [!TIP]
> Om du använder Flatpak och vill använda `$HOME`-sökvägarna för konfiguration, se
> [Flatpak tips](sv-Flatpak-Tips#konfiguration-i-home-sökvägar).
