# Installera Woggle

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Installation)

Woggle fungerar på Linux och Windows (x86_64).

## ScoutLink-installationsprogram

Enklast är installationsprogrammet från [Woggle Scripts](https://github.com/WoggleSL/woggle-scripts).

## Färdiga byggen

Ladda ner det senaste bygget från [Woggle-releaserna](https://github.com/WoggleSL/woggle/releases/latest):

- Linux: `woggle-linux-x86_64.tar.gz` (innehåller `woggle` och `woggle.png`). Packa upp och kör `woggle`.
- Windows: `woggle-windows-x86_64.zip` (innehåller `woggle.exe` och `woggle.ico`). Packa upp och kör `woggle.exe`.

Windows-byggen är inte kodsignerade, så SmartScreen kan visa en varning. Se [policyn för kodsignering](https://github.com/WoggleSL/woggle/blob/main/CODE_SIGNING_POLICY.md).

Woggle kan uppdatera sig själv från uppdateringsfönstret. Då måste [GitHub CLI](https://cli.github.com/) (`gh`) vara installerat och inloggat.

## Bygg från källkod

Krav: [Rust-verktygskedjan](https://www.rust-lang.org/tools/install), git och systempaketen som listas i `.github/linux-deps.txt` på Linux.

```sh
git clone https://github.com/WoggleSL/woggle.git
cd woggle
python3 tools/build.py
```

Byggskriptet kör ett release-bygge med begränsad minnesanvändning. `cargo build --release` fungerar också.

## Var konfigurationen ligger

Woggle använder Halloys konfigurationsformat. Från v2.0.0 är konfigurationsfilen `config.toml` i Woggles egen mapp:

* Linux: `$XDG_CONFIG_HOME/woggle` eller `~/.config/woggle`
* Windows: `%AppData%\woggle`

Se [Konfiguration](sv-Configuration).

Woggle är baserat på [Halloy](https://github.com/squidowl/halloy). För Halloys egna paket (Homebrew, Flatpak och så vidare), se Halloy-projektet.
