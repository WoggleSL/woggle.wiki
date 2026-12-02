# Konfiguration

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Configuration)

> [!NOTE]
> Woggle bruger Halloys konfigurationsformat, så referencesiderne for konfiguration her på wikien kommer fra Halloy og gælder stadig. Fra v1.2.0 har Woggle sine egne `woggle`-mapper, som står herunder. Ved første opstart kopieres det, der mangler, fra de gamle `halloy`-mapper, én gang, og derefter rører Woggle dem ikke. v1.1.0 og ældre bruger `halloy`-mapperne.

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

* Windows: `%AppData%\woggle`
* macOS: `~/Library/Application Support/woggle` eller `$HOME/.config/woggle`
* Linux: `$XDG_CONFIG_HOME/woggle`, `$HOME/.config/woggle` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/config/woggle` (Flatpak)

> [!TIP]
> Hvis du bruger Flatpak og vil bruge `$HOME`-stierne til konfiguration, se
> [Flatpak tips](Flatpak-Tips#configuration-in-home-paths) (engelsk).
