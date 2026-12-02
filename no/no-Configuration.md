# Konfigurasjon

Denne siden er en oversettelse. Hjelp til å forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/no-Configuration)

> [!NOTE]
> Woggle bruker Halloys konfigurasjonsformat, så referansesidene for konfigurasjon her på wikien kommer fra Halloy og gjelder fortsatt. Fra v1.2.0 har Woggle egne `woggle`-mapper, listet under. Ved første oppstart kopieres det som mangler fra de gamle `halloy`-mappene, én gang, og etter det rører Woggle dem ikke. v1.1.0 og eldre bruker `halloy`-mappene.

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

* Windows: `%AppData%\woggle`
* macOS: `~/Library/Application Support/woggle` eller `$HOME/.config/woggle`
* Linux: `$XDG_CONFIG_HOME/woggle`, `$HOME/.config/woggle` eller `$HOME/.var/app/io.github.WoggleSL.Woggle/config/woggle` (Flatpak)

> [!TIP]
> For Flatpak-brukere som vil bruke `$HOME`-stiene til konfigurasjon, se
> [Flatpak tips](Flatpak-Tips#configuration-in-home-paths) (engelsk).
