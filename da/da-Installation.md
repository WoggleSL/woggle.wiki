# Installer Woggle

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Installation)

Woggle kører på Linux og Windows (x86_64).

## ScoutLink-installer

Det nemmeste er installeren fra [Woggle Scripts](https://github.com/WoggleSL/woggle-scripts).

## Færdige builds

Download den nyeste build fra [Woggle-udgivelserne](https://github.com/WoggleSL/woggle/releases/latest):

- Linux: `woggle-linux-x86_64.tar.gz` (indeholder `woggle` og `woggle.png`). Pak ud og kør `woggle`.
- Windows: `woggle-windows-x86_64.zip` (indeholder `woggle.exe` og `woggle.ico`). Pak ud og kør `woggle.exe`.

Windows-builds er ikke kodesignerede, så SmartScreen kan vise en advarsel. Se [politikken for kodesignering](https://github.com/WoggleSL/woggle/blob/main/CODE_SIGNING_POLICY.md).

Woggle kan opdatere sig selv fra opdateringsvinduet. Det kræver, at [GitHub CLI](https://cli.github.com/) (`gh`) er installeret og logget ind.

## Byg fra kildekode

Krav: [Rust-værktøjskæden](https://www.rust-lang.org/tools/install), git og systempakkerne på listen i `.github/linux-deps.txt` på Linux.

```sh
git clone https://github.com/WoggleSL/woggle.git
cd woggle
python3 tools/build.py
```

Build-scriptet kører en release-build med begrænset hukommelsesforbrug. `cargo build --release` virker også.

## Hvor konfigurationen ligger

Woggle bruger Halloys konfigurationsformat. Fra v2.0.0 er konfigurationsfilen `config.toml` i Woggles egen mappe:

* Linux: `$XDG_CONFIG_HOME/woggle` eller `~/.config/woggle`
* Windows: `%AppData%\woggle`

Se [Konfiguration](da-Configuration).

Woggle er baseret på [Halloy](https://github.com/squidowl/halloy). Til Halloys egne pakker (Homebrew, Flatpak og så videre), se Halloy-projektet.
