# Bygge for Flatpak

*Oversatt fra [engelsk](no-Building-for-Flatpak). Rediger gjerne på GitHub.*

Denne guiden hjelper deg med å bygge og/eller teste commits av Woggle som ikke er utgitt ennå,
som flatpak.

Hvis du ikke har gjort det allerede, klon [Woggle-repoet][halloy-repo] til
din lokale maskin.

## Krav

- [flatpak-builder][flatpak-builder]

Husk å installere alle avhengighetene til verktøyet/verktøyene over.

## Bygge og installere Flatpak lokalt med byggeskriptet

Det finnes et byggeskript for flatpak som genererer byggefilene og installerer
flatpaken lokalt for brukeren din.

Kjør dette fra rotmappen i din Woggle-checkout:

```bash
./scripts/flatpak.sh
```

Flatpaken din skal nå være bygget, installert lokalt og klar til bruk.

God testing!

## Kildefil for Flatpak-bygget

Flatpak-manifestet krever en `generated-sources.json`-fil som inneholder
alle Rust-crate-avhengighetene til Woggle.

Du kan skaffe denne filen på to måter:

### Generere kildefilen manuelt

Du trenger [flatpak-cargo-generator][flatpak-cargo-generator] for å generere
kildefilen.

Når du har installert generatoren, kjør denne kommandoen:

```bash
python3 <flatpak-builder-tools-path>/cargo/flatpak-cargo-generator.py -o <halloy-checkout-path>/assets/flatpak/generated-sources.json
```

### Gjenbruke kildefilen fra byggeskriptet

Hvis du kjørte skriptet `./scripts/flatpak.sh` ovenfor, er filen `generated-sources.json`
allerede generert for deg, og du finner den i
`./assets/flatpak/generated-sources.json`.

## Utgivelse på Flathub

Woggle er ikke på Flathub ennå. Se [issue #19](https://github.com/WoggleSL/woggle/issues/19).
