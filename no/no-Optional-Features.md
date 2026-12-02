# Valgfrie funksjoner

*Oversatt fra [engelsk](no-Optional-Features). Rediger gjerne på GitHub.*

Woggle støtter valgfrie funksjoner som kan slås på under kompilering for å gi ekstra funksjonalitet. De er ikke med som standard, for å holde binærfilen liten og kompileringen rask.

## Bygge med funksjoner

For å bygge Woggle med bestemte funksjoner bruker du flagget `--features`:

```bash
# Build with a feature
cargo build --features tor

# Build release with features
cargo build --release --features tor
```

## Tilgjengelige funksjoner

### `iosevka-font`

Tar med standardfonten Iosevka Term i programmet.
Slått på som standard.

### `tor`

Slår på støtte for Tor-nettverket, for anonyme IRC-forbindelser.
Ikke slått på som standard.

Se [Proxy-oppsett](no-Proxy#tor) for bruk.
