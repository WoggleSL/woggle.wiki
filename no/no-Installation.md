# Installere Woggle

Denne siden er en oversettelse. Hjelp til å forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/no-Installation)

Woggle kjører på Linux og Windows (x86_64).

## ScoutLink-installasjonsprogram

Enklest er installasjonsprogrammet fra [Woggle Scripts](https://github.com/WoggleSL/woggle-scripts).

## Ferdige bygg

Last ned siste bygg fra [Woggle-utgivelsene](https://github.com/WoggleSL/woggle/releases/latest):

- Linux: `woggle-linux-x86_64.tar.gz` (inneholder `woggle` og `woggle.png`). Pakk ut og kjør `woggle`.
- Windows: `woggle-windows-x86_64.zip` (inneholder `woggle.exe` og `woggle.ico`). Pakk ut og kjør `woggle.exe`.

Windows-byggene er ikke kodesignert, så SmartScreen kan vise en advarsel. Se [retningslinjene for kodesignering](https://github.com/WoggleSL/woggle/blob/main/CODE_SIGNING_POLICY.md).

Woggle kan oppdatere seg selv fra oppdateringsvinduet. Da må [GitHub CLI](https://cli.github.com/) (`gh`) være installert og innlogget.

## Bygg fra kildekode

Krav: [Rust-verktøykjeden](https://www.rust-lang.org/tools/install), git, og systempakkene i `.github/linux-deps.txt` på Linux.

```sh
git clone https://github.com/WoggleSL/woggle.git
cd woggle
python3 tools/build.py
```

Byggescriptet kjører et release-bygg med begrenset minnebruk. `cargo build --release` fungerer også.

## Hvor konfigurasjonen ligger

Woggle bruker Halloys konfigurasjonsformat. Fra v2.0.0 er konfigurasjonsfilen `config.toml` i Woggles egen mappe:

* Linux: `$XDG_CONFIG_HOME/woggle` eller `~/.config/woggle`
* Windows: `%AppData%\woggle`

Se [Konfigurasjon](no-Configuration).

Woggle er basert på [Halloy](https://github.com/squidowl/halloy). For Halloys egne pakker (Homebrew, Flatpak og så videre), se Halloy-prosjektet.
