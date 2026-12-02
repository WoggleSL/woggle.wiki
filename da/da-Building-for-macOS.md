# Bygning til macOS

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Building-for-macOS)

> [!WARNING]
> Woggle udgiver kun builds til Linux og Windows. Denne guide stammer fra Halloy og er ikke testet for Woggle.

Denne guide forklarer, hvordan du bygger Woggle-`.app` til macOS. Hvis du vil installere en signeret udgivelsesversion af Woggle på macOS, bør du i stedet se dokumentationen om [Installation](da-Installation).

## Forudsætninger

- **macOS 11.0 eller nyere**
- [**Seneste Rust-toolchain**](https://www.rust-lang.org/tools/install)
- **Xcode Command Line Tools** (`xcode-select --install` eller <https://developer.apple.com/download/all/>)

## Trin

1. **Klon repositoriet**

   Hvis du ikke allerede har gjort det, så klon Woggle-repositoriet:

   ```sh
   git clone https://github.com/WoggleSL/woggle.git
   cd woggle
   ```

2. **Kør byggescriptet**

   Kør scriptet `build-macos`:

   ```sh
   ./scripts/build-macos.sh
   ```

   Scriptet vil:
   - Bygge Woggle-binæren til både `x86_64`- og `aarch64`-arkitekturerne.
   - Kombinere dem til en universal binær med `lipo`.
   - Kopiere binæren og ressourcerne ind i en macOS `.app`-bundleskabelon, som ligger i `assets/macos/Woggle.app`.
   - Placere `.app`-bundlet i `target/packaging/macos`.

3. **Find det byggede program**

   Når scriptet er færdigt, finder du det genererede `.app`-bundle her:

   ```
   target/packaging/macos/Woggle.app
   ```
