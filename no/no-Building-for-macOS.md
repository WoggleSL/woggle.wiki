# Bygge for macOS

*Oversatt fra [engelsk](no-Building-for-macOS). Rediger gjerne på GitHub.*

> [!WARNING]
> Woggle publiserer bare builds for Linux og Windows. Denne guiden kommer fra Halloy og er ikke testet for Woggle.

Denne guiden forklarer hvordan du bygger Woggle-`.app` for macOS. Hvis du vil installere en signert utgivelse av Woggle på macOS, bør du heller se dokumentasjonen om [installasjon](no-Installation).

## Forutsetninger

- **macOS 11.0 eller nyere**
- [**Nyeste Rust-verktøykjede**](https://www.rust-lang.org/tools/install)
- **Xcode Command Line Tools** (`xcode-select --install` eller <https://developer.apple.com/download/all/>)

## Steg

1. **Klon repoet**

   Hvis du ikke har gjort det allerede, klon Woggle-repoet:

   ```sh
   git clone https://github.com/WoggleSL/woggle.git
   cd woggle
   ```

2. **Kjør byggeskriptet**

   Kjør skriptet `build-macos`:

   ```sh
   ./scripts/build-macos.sh
   ```

   Dette skriptet gjør følgende:
   - Bygger Woggle-binærfilen for både `x86_64` og `aarch64`.
   - Slår dem sammen til en universalbinær med `lipo`.
   - Kopierer binærfilen og ressursene inn i en `.app`-mal for macOS som ligger i `assets/macos/Woggle.app`.
   - Legger `.app`-pakken i `target/packaging/macos`.

3. **Finn det ferdige programmet**

   Når skriptet er ferdig, ligger den genererte `.app`-pakken her:

   ```
   target/packaging/macos/Woggle.app
   ```
