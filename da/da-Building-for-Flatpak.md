# Bygning til Flatpak

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Building-for-Flatpak)

Denne guide hjælper dig med at bygge og/eller teste ikke-udgivne commits af Woggle
til flatpak.

Hvis du ikke allerede har gjort det, så klon [Woggle-repositoriet][halloy-repo] til
din lokale maskine.

## Krav

- [flatpak-builder][flatpak-builder]

Sørg for at installere alle afhængigheder til ovenstående værktøj(er).

## Byg og installér Flatpak lokalt med byggescriptet

Der findes et flatpak-byggescript, som genererer byggefilerne og installerer
flatpak'en lokalt for din bruger.

Kør blot dette fra roden af dit Woggle-checkout:

```bash
./scripts/flatpak.sh
```

Din flatpak er nu bygget, installeret lokalt og klar til brug.

God fornøjelse med at teste!

## Byggekildefil til Flatpak

Flatpak-manifestet kræver en `generated-sources.json`-fil, som indeholder
alle Rust-crate-afhængighederne til Woggle.

Du kan få denne fil på to forskellige måder:

### Generér kildefilen manuelt

Du skal bruge [flatpak-cargo-generator][flatpak-cargo-generator] til at generere
kildefilen.

Når generatoren er installeret, kør følgende kommando:

```bash
python3 <flatpak-builder-tools-path>/cargo/flatpak-cargo-generator.py -o <halloy-checkout-path>/assets/flatpak/generated-sources.json
```

### Genbrug en eksisterende kildefil fra byggescriptet

Hvis du har kørt scriptet `./scripts/flatpak.sh` ovenfor, er filen `generated-sources.json`
allerede genereret til dig og findes på
`./assets/flatpak/generated-sources.json`.

## Udgivelse på Flathub

Woggle er der ikke endnu. Se [issue #19](https://github.com/WoggleSL/woggle/issues/19).
