# Flatpak Tips

Here are a collection of tips for using the Flatpak version of Woggle.

## Wayland clipboard issues

There are currently [Wayland clipboard issues](https://github.com/1Password/arboard/issues/223)
with some desktop environments.

There is a workaround that might work, but first test this:

```sh
flatpak run --nosocket=wayland io.github.WoggleSL.Woggle
```

If this works, you can set the override permanently:
```sh
flatpak override --user --nosocket=wayland io.github.WoggleSL.Woggle
```

Your mileage may vary, but turning off Wayland like this may cause UI issues.

You can follow our [issue here](https://github.com/flathub/org.squidowl.halloy/issues/52).

## Keyring access

To access keyrings while running in Flatpak, you will need to manually grant your install of
Woggle access to the system keyring. You can do this by running:


```bash
flatpak override --user --talk-name=org.freedesktop.secrets io.github.WoggleSL.Woggle
```

## Filesystem access for file transfers

If you want to save file transfers to your specified [`file_transfers.save_directory`](File-Transfer#save-directory), you'll
need to grant Flatpak access to the folder:


```bash
flatpak override --user --filesystem=~/Downloads io.github.WoggleSL.Woggle
```

## Configuration in `$HOME` paths

When using Flatpak, the location of your Halloy data is `~/.var/app/io.github.WoggleSL.Woggle`.

If you want to access your configuration data via the `$HOME` paths, this
section will help you do so.

If you've not been using Flatpak to configure Woggle yet, or you want to use
existing configuration located in your `$HOME` paths, then skip to the
[override section](Flatpak-Tips#sharing-data-with-home-paths).

### Existing Flatpak installation and usage

If you've been running and using Flatpak, then your data folders
(`~/.var/app/io.github.WoggleSL.Woggle`) needs to be symlinked to your `$HOME`
folders.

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

### Sharing data with `$HOME` paths

Flatpak by default does not allow access to the `$HOME` directory. You will need
to grant access and then symlink the Woggle paths to the correct locations.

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

Your configuration data will now be shared with the `$HOME` paths.
