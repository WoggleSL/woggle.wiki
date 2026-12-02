# Filuploads

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-File-Uploads)

Woggle understøtter filuploads via IRC-udvidelsen [`soju.im/filehost`](https://soju.im/filehost). Når en fil er uploadet, indsættes den resulterende URL i beskedinputtet.

Uploads kan udløses ved at:

- Bruge knappen <kbd>+</kbd> i bufferen
- Trække og slippe en fil ned i vinduet (hvis det er aktiveret med [`filehost.file_drop`](da-File-Upload#file-drop))
- Indsætte en fil i vinduet
- Bruge kommandoen [`/upload`](da-Commands#typer)

> [!NOTE]
> Filehost kræver, at din server annoncerer understøttelse af det i overensstemmelse med specifikationen. Alternativt kan [`servers.<server>.filehost.override_url`](da-Servers#override-url) sættes for at bruge en vilkårlig filehost i stedet.

## Serverunderstøttelse

En server kan sætte et `ISUPPORT`-token for at levere en filehost.

### Ergo

Ergo understøtter filehost indbygget via `additional-isupport`. Tilføj følgende til din `ircd.yaml`:

```yaml
server:
  additional-isupport:
    "soju.im/FILEHOST": "https://your-filehost-url/upload"
```

### soju

soju understøtter filehost via sit eget `soju.im/FILEHOST`-token. Konfigurér filehost [i din soju-konfiguration](https://codeberg.org/emersion/soju/src/branch/master/doc/file-upload.md).

soju annoncerer den konfigurerede URL til klienter via `soju.im/FILEHOST`. For netværk, der leveres af bouncer, bruger Woggle bouncerens filehost.

### ircv3-filehost-server

[ircv3-filehost-server](https://codeberg.org/whitequark/ircv3-filehost-server) kan bruges som supplement til en IRCd/bouncer og leverer filehost-funktionalitet, som IRCd'en/bouncen så kan annoncere til klienter.

### convoyeur

[convoyeur](https://codeberg.org/classabbyamp/convoyeur) kan fungere som proxy til eksterne filuploadtjenester.

### Andre

Hvis din server ikke tillader at annoncere et filehost-token, eller du ikke styrer IRC-serveren, kan du konfigurere en URL manuelt via [`filehost.override_url`](da-Servers#override_url).

## Godkendelse

[`filehost.credentials`](da-Servers#credentials) styrer, om og hvilke loginoplysninger Woggle sender med uploadanmodninger. Standarden er `"server"`, som sender de SASL-loginoplysninger, der bruges til at forbinde til serveren (hvis de er angivet).

- **SASL PLAIN** — sender en `Authorization`-header med serverens `username:password`
- **SASL EXTERNAL** — fremviser klientcertifikatet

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

## Begrænsninger

- Træk og slip understøttes ikke på Wayland.
- Træk og slip virker kun i den fokuserede buffer.
- Når der forbindes gennem soju, videregives downstream-serveres filehosts ikke til underordnede netværk. Soju understøtter ikke videresendelse af `FILEHOST`-ISUPPORT-tokens fra downstream-servere (se [soju#374](https://codeberg.org/emersion/soju/issues/374)). Du kan sætte [`filehost.override_url`](da-Servers#override_url) for at omgå det.

## Konfigurationsreference

- [Servere — filehost](da-Servers#filehost) — filehost-konfiguration pr. server
- [Filupload](da-File-Upload) — globale filehost-indstillinger
