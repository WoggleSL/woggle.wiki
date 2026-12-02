# Bygga för macOS

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Building-for-macOS)

> [!WARNING]
> Woggle publicerar bara builds för Linux och Windows. Den här guiden kommer från Halloy och är inte testad för Woggle.

Den här guiden förklarar hur du bygger Woggles `.app` för macOS. Vill du installera en signerad release av Woggle på macOS ska du i stället läsa [Installation](sv-Installation).

## Förutsättningar

- **macOS 11.0 eller senare**
- [**Senaste Rust-toolchain**](https://www.rust-lang.org/tools/install)
- **Xcode Command Line Tools** (`xcode-select --install` eller <https://developer.apple.com/download/all/>)

## Steg

1. **Klona repot**

   Om du inte redan har gjort det, klona Woggle-repot:

   ```sh
   git clone https://github.com/WoggleSL/woggle.git
   cd woggle
   ```

2. **Kör byggskriptet**

   Kör skriptet `build-macos`:

   ```sh
   ./scripts/build-macos.sh
   ```

   Skriptet gör följande:
   - Bygger Woggle-binären för både `x86_64` och `aarch64`.
   - Slår ihop dem till en universell binär med `lipo`.
   - Kopierar binären och resurserna till en mall för `.app`-paket i `assets/macos/Woggle.app`.
   - Lägger `.app`-paketet i `target/packaging/macos`.

3. **Hitta det byggda programmet**

   När skriptet är klart hittar du det genererade `.app`-paketet här:

   ```
   target/packaging/macos/Woggle.app
   ```
