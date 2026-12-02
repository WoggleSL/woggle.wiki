# Valfria funktioner

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Optional-Features)

Woggle har valfria funktioner som kan slås på vid kompilering för att ge extra funktionalitet. De ingår inte som standard, för att hålla binären liten och kompileringen snabb.

## Bygga med funktioner

För att bygga Woggle med vissa funktioner använder du flaggan `--features`:

```bash
# Build with a feature
cargo build --features tor

# Build release with features
cargo build --release --features tor
```

## Tillgängliga funktioner

### `iosevka-font`

Bäddar in standardteckensnittet, Iosevka Term.
På som standard.

### `tor`

Slår på stöd för Tor-nätverket för anonyma IRC-anslutningar.
Inte på som standard.

Se [Proxykonfiguration](sv-Proxy#tor) för hur du använder det.
