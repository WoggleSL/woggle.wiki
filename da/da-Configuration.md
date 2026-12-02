# Konfiguration

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Configuration)

> [!NOTE]
> Woggle bruger Halloys konfigurationsformat, så referencesiderne for konfiguration her på wikien kommer fra Halloy og gælder stadig. Stierne er uændrede: Woggle læser `config.toml` fra de samme `halloy`-mapper, som står herunder.

Woggle bruger en TOML-fil, der hedder `config.toml`, til konfiguration. Specifikationen for filformatet ([TOML](https://toml.io/)) findes på [https://toml.io/](https://toml.io/).

En standardfil bliver oprettet i [konfigurationsmappen](#mappe), første gang du starter Woggle.

> [!TIP]
> De fleste ændringer i konfigurationen kan tages i brug ved at genindlæse konfigurationsfilen fra sidepanelets menu, med en [genvej](Keyboard) (engelsk), eller fra kommandolinjen

Se disse guides for eksempler på konfiguration (alle på engelsk):
- [Example Server Configurations](Example-Server-Configurations) (engelsk)
- [Multiple Servers](Multiple-Servers) (engelsk)
- [Connect with soju](Connect-with-soju) (engelsk)
- [Connect with ZNC](Connect-with-ZNC) (engelsk)

## Mappe

Hvor konfigurationsmappen ligger, afhænger af dit system:

* Windows: `%AppData%\halloy`
* macOS: `~/Library/Application Support/halloy` eller `$HOME/.config/halloy`
* Linux: `$XDG_CONFIG_HOME/halloy`, `$HOME/.config/halloy` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/config/halloy` (Flatpak)

> [!TIP]
> Hvis du bruger Flatpak og vil bruge `$HOME`-stierne til konfiguration, se
> [Flatpak tips](Flatpak-Tips#configuration-in-home-paths) (engelsk).
