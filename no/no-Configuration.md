# Konfigurasjon

Denne siden er en oversettelse. Hjelp til å forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/no-Configuration)

> [!NOTE]
> Woggle bruker Halloys konfigurasjonsformat, så referansesidene for konfigurasjon her på wikien kommer fra Halloy og gjelder fortsatt. Stiene er uendret: Woggle leser `config.toml` fra de samme `halloy`-mappene som er listet under.

Woggle bruker en TOML-fil som heter `config.toml` til konfigurasjon. Spesifikasjonen for filformatet ([TOML](https://toml.io/)) finner du på [https://toml.io/](https://toml.io/).

En standardfil opprettes i [konfigurasjonsmappen](#mappe) første gang du starter Woggle.

> [!TIP]
> De fleste endringer i konfigurasjonen kan tas i bruk ved å laste inn konfigurasjonsfilen på nytt fra sidefeltmenyen, med en [hurtigtast](Keyboard) (engelsk), eller fra kommandolinjen

Se disse guidene for eksempler på konfigurasjon (alle på engelsk):
- [Example Server Configurations](Example-Server-Configurations) (engelsk)
- [Multiple Servers](Multiple-Servers) (engelsk)
- [Connect with soju](Connect-with-soju) (engelsk)
- [Connect with ZNC](Connect-with-ZNC) (engelsk)

## Mappe

Hvor konfigurasjonsmappen ligger, avhenger av systemet ditt:

* Windows: `%AppData%\halloy`
* macOS: `~/Library/Application Support/halloy` eller `$HOME/.config/halloy`
* Linux: `$XDG_CONFIG_HOME/halloy`, `$HOME/.config/halloy` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/config/halloy` (Flatpak)

> [!TIP]
> For Flatpak-brukere som vil bruke `$HOME`-stiene til konfigurasjon, se
> [Flatpak tips](Flatpak-Tips#configuration-in-home-paths) (engelsk).
