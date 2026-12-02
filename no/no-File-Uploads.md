# Filopplastinger

*Oversatt fra [engelsk](no-File-Uploads). Rediger gjerne på GitHub.*

Woggle støtter filopplasting via IRC-utvidelsen [`soju.im/filehost`](https://soju.im/filehost). Når en fil er lastet opp, settes URL-en inn i meldingsfeltet.

Opplasting kan startes på disse måtene:

- Med <kbd>+</kbd>-knappen i bufferen
- Ved å dra og slippe en fil i vinduet (hvis det er slått på med [`filehost.file_drop`](no-File-Upload#file-drop))
- Ved å lime en fil inn i vinduet
- Med kommandoen [`/upload`](no-Commands#typer)

> [!NOTE]
> Filehost krever at serveren din annonserer støtte for det i henhold til spesifikasjonen. Alternativt kan [`servers.<server>.filehost.override_url`](no-Servers#override-url) settes for å bruke en vilkårlig filehost.

## Serverstøtte

En server kan sette et `ISUPPORT`-token for å tilby en filehost.

### Ergo

Ergo støtter filehost direkte via `additional-isupport`. Legg dette til i `ircd.yaml`:

```yaml
server:
  additional-isupport:
    "soju.im/FILEHOST": "https://your-filehost-url/upload"
```

### soju

soju støtter filehost via sitt eget `soju.im/FILEHOST`-token. Sett opp filehost [i soju-konfigurasjonen](https://codeberg.org/emersion/soju/src/branch/master/doc/file-upload.md).

soju annonserer den oppsatte URL-en til klienter via `soju.im/FILEHOST`. For nettverk som leveres av bouncer, bruker Woggle bouncerens filehost.

### ircv3-filehost-server

[ircv3-filehost-server](https://codeberg.org/whitequark/ircv3-filehost-server) kan brukes som tillegg til en IRCd/bouncer, og gir filehost-funksjonalitet som IRCd-en/bouncerens deretter kan annonsere til klienter.

### convoyeur

[convoyeur](https://codeberg.org/classabbyamp/convoyeur) kan fungere som proxy til eksterne tjenester for filopplasting. 

### Andre

Hvis serveren din ikke lar deg annonsere et filehost-token, eller du ikke styrer IRC-serveren, kan du sette opp en URL manuelt via [`filehost.override_url`](no-Servers#override_url).

## Autentisering

[`filehost.credentials`](no-Servers#credentials) styrer om og hvilke legitimasjonsopplysninger Woggle sender sammen med opplastingsforespørsler. Standard er `"server"`, som sender SASL-opplysningene som brukes til å koble til serveren (hvis de er angitt).

- **SASL PLAIN** — sender en `Authorization`-header med serverens `username:password`
- **SASL EXTERNAL** — presenterer klientsertifikatet

```toml
[servers.<name>]
server = "irc.example.com"
nickname = "you"

# credentials that will be sent to filehost
[servers.<name>.sasl.plain]
username = "you"
password = "hunter2"

# alternatively, disable sending credentials when uploading
[servers.<name>.filehost]
credentials = "none"
```

## Begrensninger

- Dra og slipp støttes ikke på Wayland.
- Dra og slipp fungerer bare i bufferen som har fokus.
- Når du kobler til via soju, sendes ikke filehoster fra oppstrøms servere videre til underordnede nettverk. Soju støtter ikke å videresende `FILEHOST`-ISUPPORT-tokens fra oppstrøms servere (se [soju#374](https://codeberg.org/emersion/soju/issues/374)). Du kan sette [`filehost.override_url`](no-Servers#override_url) for å komme rundt dette.

## Oppsettreferanse

- [Servers — filehost](no-Servers#filehost) — filehost-oppsett per server
- [File Upload](no-File-Upload) — globale filehost-innstillinger
