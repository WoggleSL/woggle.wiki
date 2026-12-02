# Flatpak-tips

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Flatpak-Tips)

Här är en samling tips för att använda Flatpak-versionen av Woggle.

## Problem med Wayland och urklipp

Just nu finns det [problem med urklipp i Wayland](https://github.com/1Password/arboard/issues/223)
i vissa skrivbordsmiljöer.

Det finns en lösning som kanske fungerar, men testa först det här:

```sh
flatpak run --nosocket=wayland io.github.WoggleSL.Woggle
```

Om det fungerar kan du sätta överstyrningen permanent:
```sh
flatpak override --user --nosocket=wayland io.github.WoggleSL.Woggle
```

Resultatet kan variera, och att stänga av Wayland på det här sättet kan ge problem med gränssnittet.

Du kan följa vårt [ärende här](https://github.com/flathub/org.squidowl.halloy/issues/52).

## Åtkomst till nyckelringen

För att komma åt nyckelringar när Woggle körs i Flatpak måste du själv ge din installation av
Woggle åtkomst till systemets nyckelring. Det gör du genom att köra:


```bash
flatpak override --user --talk-name=org.freedesktop.secrets io.github.WoggleSL.Woggle
```

## Åtkomst till filsystemet för filöverföringar

Om du vill spara filöverföringar i den mapp du angett i [`file_transfers.save_directory`](sv-File-Transfer#save-directory) måste du
ge Flatpak åtkomst till mappen:


```bash
flatpak override --user --filesystem=~/Downloads io.github.WoggleSL.Woggle
```

## Konfiguration i `$HOME`-sökvägar

När du använder Flatpak ligger din Halloy-data i `~/.var/app/io.github.WoggleSL.Woggle`.

Vill du komma åt din konfigurationsdata via `$HOME`-sökvägarna hjälper det
här avsnittet dig att göra det.

Om du inte har använt Flatpak för att konfigurera Woggle ännu, eller om du vill använda
befintlig konfiguration som ligger i dina `$HOME`-sökvägar, hoppa till
[avsnittet om överstyrning](sv-Flatpak-Tips#dela-data-med-home-sökvägar).

### Befintlig Flatpak-installation som används

Om du redan har kört och använt Flatpak måste dina datamappar
(`~/.var/app/io.github.WoggleSL.Woggle`) länkas med symboliska länkar till dina `$HOME`-mappar.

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

### Dela data med `$HOME`-sökvägar

Flatpak ger som standard inte åtkomst till `$HOME`-mappen. Du måste
ge åtkomst och sedan länka Woggles sökvägar till rätt platser med symboliska länkar.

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

Nu delas din konfigurationsdata med `$HOME`-sökvägarna.
