# Flatpak-tips

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Flatpak-Tips)

Her er en samling tips til brug af Flatpak-versionen af Woggle.

## Problemer med Wayland-udklipsholderen

Der er i øjeblikket [problemer med Wayland-udklipsholderen](https://github.com/1Password/arboard/issues/223)
i nogle skrivebordsmiljøer.

Der findes en løsning, som måske virker, men test først dette:

```sh
flatpak run --nosocket=wayland io.github.WoggleSL.Woggle
```

Hvis det virker, kan du sætte overstyringen permanent:
```sh
flatpak override --user --nosocket=wayland io.github.WoggleSL.Woggle
```

Det kan variere, og når Wayland slås fra på den måde, kan det give problemer i brugerfladen.

Du kan følge vores [issue her](https://github.com/flathub/org.squidowl.halloy/issues/52).

## Adgang til nøglering

For at få adgang til nøgleringe, mens Woggle kører i Flatpak, skal du manuelt give din installation af
Woggle adgang til systemets nøglering. Det kan du gøre ved at køre:


```bash
flatpak override --user --talk-name=org.freedesktop.secrets io.github.WoggleSL.Woggle
```

## Filsystemadgang til filoverførsler

Hvis du vil gemme filoverførsler i din angivne [`file_transfers.save_directory`](da-File-Transfer#save-directory), skal
du give Flatpak adgang til mappen:


```bash
flatpak override --user --filesystem=~/Downloads io.github.WoggleSL.Woggle
```

## Konfiguration i `$HOME`-stier

Når du bruger Flatpak, ligger dine Halloy-data i `~/.var/app/io.github.WoggleSL.Woggle`.

Hvis du vil tilgå dine konfigurationsdata via `$HOME`-stierne, hjælper dette
afsnit dig med det.

Hvis du endnu ikke har brugt Flatpak til at konfigurere Woggle, eller du vil bruge
eksisterende konfiguration i dine `$HOME`-stier, så spring til
[overstyringsafsnittet](da-Flatpak-Tips#deling-af-data-med-home-stier).

### Eksisterende Flatpak-installation og -brug

Hvis du allerede har kørt og brugt Flatpak, skal dine datamapper
(`~/.var/app/io.github.WoggleSL.Woggle`) symlinkes til dine `$HOME`-
mapper.

```sh
# rename your existing Flatpak config & data
mv ~/.var/app/io.github.WoggleSL.Woggle/cache/woggle ~/.var/app/io.github.WoggleSL.Woggle/cache/woggle.bak
mv ~/.var/app/io.github.WoggleSL.Woggle/config/woggle ~/.var/app/io.github.WoggleSL.Woggle/config/woggle.bak
mv ~/.var/app/io.github.WoggleSL.Woggle/data/woggle ~/.var/app/io.github.WoggleSL.Woggle/data/woggle.bak

# renaming any existing data to prevent being overwritten
mv ~/.cache/woggle ~/.cache/woggle.bak
mv ~/.config/woggle ~/.config/woggle.bak
mv ~/.local/share/woggle ~/.local/share/woggle.bak

# restore your data from the Flatpak to the $HOME paths
cp -R ~/.var/app/io.github.WoggleSL.Woggle/cache/woggle.bak ~/.cache/woggle
cp -R ~/.var/app/io.github.WoggleSL.Woggle/config/woggle.bak ~/.config/woggle
cp -R ~/.var/app/io.github.WoggleSL.Woggle/data/woggle.bak ~/.local/share/woggle
```

### Deling af data med `$HOME`-stier

Flatpak tillader som standard ikke adgang til `$HOME`-mappen. Du skal
give adgang og derefter symlinke Woggle-stierne til de rigtige placeringer.

```sh
flatpak override --user \
  --filesystem=~/.cache/woggle:create \
  --filesystem=~/.config/woggle:create \
  --filesystem=~/.local/share/woggle:create \
  io.github.WoggleSL.Woggle

ln -s ~/.cache/woggle ~/.var/app/io.github.WoggleSL.Woggle/cache/woggle
ln -s ~/.config/woggle ~/.var/app/io.github.WoggleSL.Woggle/config/woggle
ln -s ~/.local/share/woggle ~/.var/app/io.github.WoggleSL.Woggle/data/woggle
```

Dine konfigurationsdata deles nu med `$HOME`-stierne.
