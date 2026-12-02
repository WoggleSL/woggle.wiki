# Valgfrie funktioner

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Optional-Features)

Woggle understøtter valgfrie funktioner, der kan aktiveres under kompilering for at tilføje ekstra funktionalitet. Disse funktioner er ikke med som standard, for at holde binæren lille og kompileringen hurtig.

## Bygning med funktioner

For at bygge Woggle med bestemte funktioner skal du bruge flaget `--features`:

```bash
# Build with a feature
cargo build --features tor

# Build release with features
cargo build --release --features tor
```

## Tilgængelige funktioner

### `iosevka-font`

Aktiverer medsendelse af standardskrifttypen, Iosevka Term.
Aktiveret som standard.

### `tor`

Aktiverer understøttelse af Tor-netværket til anonyme IRC-forbindelser.
Ikke aktiveret som standard.

Se [Proxykonfiguration](da-Proxy#tor) for detaljer om brug.
