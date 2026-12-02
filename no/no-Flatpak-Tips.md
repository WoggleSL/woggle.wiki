# Flatpak-tips

*Oversatt fra [engelsk](no-Flatpak-Tips). Rediger gjerne på GitHub.*

Her er en samling tips for å bruke Flatpak-versjonen av Woggle.

## Problemer med utklippstavlen på Wayland

Det finnes for tiden [problemer med utklippstavlen på Wayland](https://github.com/1Password/arboard/issues/223)
i noen skrivebordsmiljøer.

Det finnes en omvei som kan fungere, men test dette først:

```sh
flatpak run --nosocket=wayland io.github.WoggleSL.Woggle
```

Hvis dette fungerer, kan du sette overstyringen permanent:
```sh
flatpak override --user --nosocket=wayland io.github.WoggleSL.Woggle
```

Resultatet kan variere, og å slå av Wayland på denne måten kan gi problemer med brukergrensesnittet.

Du kan følge [saken vår her](https://github.com/flathub/org.squidowl.halloy/issues/52).

## Tilgang til nøkkelring

For å bruke nøkkelringer når Woggle kjører i Flatpak, må du manuelt gi din installasjon av
Woggle tilgang til systemets nøkkelring. Det gjør du ved å kjøre:


```bash
flatpak override --user --talk-name=org.freedesktop.secrets io.github.WoggleSL.Woggle
```

## Tilgang til filsystemet for filoverføringer

Hvis du vil lagre filoverføringer i mappen du har angitt i [`file_transfers.save_directory`](no-File-Transfer#save-directory), må du
gi Flatpak tilgang til mappen:


```bash
flatpak override --user --filesystem=~/Downloads io.github.WoggleSL.Woggle
```

## Konfigurasjon i `$HOME`-stier

Når du bruker Flatpak, ligger Halloy-dataene dine i `~/.var/app/io.github.WoggleSL.Woggle`.

Hvis du vil nå konfigurasjonen via `$HOME`-stiene, hjelper denne
seksjonen deg med det.

Hvis du ikke har brukt Flatpak til å sette opp Woggle ennå, eller du vil bruke
eksisterende konfigurasjon som ligger i `$HOME`-stiene dine, kan du gå rett til
[overstyringsseksjonen](no-Flatpak-Tips#dele-data-med-home-stier).

### Eksisterende Flatpak-installasjon og bruk

Hvis du har kjørt og brukt Flatpak, må datamappene dine
(`~/.var/app/io.github.WoggleSL.Woggle`) lenkes symbolsk til `$HOME`-mappene
dine.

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

### Dele data med `$HOME`-stier

Flatpak tillater som standard ikke tilgang til `$HOME`-mappen. Du må
gi tilgang og deretter lage symbolske lenker fra Woggle-stiene til riktig sted.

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

Konfigurasjonsdataene dine deles nå med `$HOME`-stiene.
