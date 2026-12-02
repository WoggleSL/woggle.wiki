# Bygga för Flatpak

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Building-for-Flatpak)

Den här guiden hjälper dig att bygga och/eller testa Woggle-commits som inte är släppta ännu
som flatpak.

Om du inte redan har gjort det, klona [Woggle-repot][halloy-repo] till
din lokala maskin.

## Krav

- [flatpak-builder][flatpak-builder]

Se till att installera alla beroenden för verktygen ovan.

## Bygga och installera Flatpak lokalt med byggskriptet

Det finns ett byggskript för flatpak som genererar byggfilerna och installerar
flatpaken lokalt för din användare.

Kör det här från rotmappen i din Woggle-checkout:

```bash
./scripts/flatpak.sh
```

Nu ska din flatpak vara byggd, installerad lokalt och redo att användas.

Lycka till med testandet!

## Källfilen för flatpak-bygget

Flatpak-manifestet kräver en `generated-sources.json`-fil som innehåller
alla Rust-crates som Woggle är beroende av.

Du kan få tag på filen på två sätt:

### Generera källfilen manuellt

Du behöver [flatpak-cargo-generator][flatpak-cargo-generator] för att generera
källfilen.

När du har installerat generatorn kör du följande kommando:

```bash
python3 <flatpak-builder-tools-path>/cargo/flatpak-cargo-generator.py -o <halloy-checkout-path>/assets/flatpak/generated-sources.json
```

### Återanvända befintlig källfil från byggskriptet

Om du körde skriptet `./scripts/flatpak.sh` ovan har filen `generated-sources.json`
redan genererats åt dig. Du hittar den i
`./assets/flatpak/generated-sources.json`.

## Släppa på Flathub

Woggle finns inte på Flathub än. Se [ärende #19](https://github.com/WoggleSL/woggle/issues/19).
