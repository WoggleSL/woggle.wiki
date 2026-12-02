# Filuppladdningar

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-File-Uploads)

Woggle stöder filuppladdning via IRC-tillägget [`soju.im/filehost`](https://soju.im/filehost). När en fil har laddats upp läggs den resulterande URL:en in i meddelandefältet.

Uppladdning kan startas genom att:

- Använda knappen <kbd>+</kbd> i bufferten
- Dra och släppa en fil i fönstret (om det är på med [`filehost.file_drop`](sv-File-Upload#file-drop))
- Klistra in en fil i fönstret
- Använda kommandot [`/upload`](sv-Commands#typer)

> [!NOTE]
> Filehost kräver att din server annonserar stöd för det enligt specifikationen. Alternativt kan [`servers.<server>.filehost.override_url`](sv-Servers#override-url) sättas för att använda valfri filhost i stället.

## Serverstöd

En server kan sätta en `ISUPPORT`-token för att tillhandahålla en filhost.

### Ergo

Ergo stöder filehost direkt via `additional-isupport`. Lägg till följande i din `ircd.yaml`:

```yaml
server:
  additional-isupport:
    "soju.im/FILEHOST": "https://your-filehost-url/upload"
```

### soju

soju stöder filehost via sin egen token `soju.im/FILEHOST`. Konfigurera filehost [i din soju-konfiguration](https://codeberg.org/emersion/soju/src/branch/master/doc/file-upload.md).

soju annonserar den konfigurerade URL:en till klienter via `soju.im/FILEHOST`. För nätverk som kommer via bouncern använder Woggle bouncerns filhost.

### ircv3-filehost-server

[ircv3-filehost-server](https://codeberg.org/whitequark/ircv3-filehost-server) kan användas som komplement till en IRCd/bouncer och ger filhostfunktionalitet som IRCd:n/bouncern sedan kan annonsera till klienter.

### convoyeur

[convoyeur](https://codeberg.org/classabbyamp/convoyeur) kan fungera som proxy till externa tjänster för filuppladdning. 

### Övriga

Om din server inte kan annonsera en filhost-token, eller om du inte styr IRC-servern, kan du ställa in en URL manuellt med [`filehost.override_url`](sv-Servers#override_url).

## Autentisering

[`filehost.credentials`](sv-Servers#credentials) styr om och vilka inloggningsuppgifter Woggle skickar med uppladdningsförfrågningar. Standardvärdet är `"server"`, som skickar de SASL-uppgifter som används för att ansluta till servern (om de har angetts).

- **SASL PLAIN**: skickar en `Authorization`-header med serverns `username:password`
- **SASL EXTERNAL**: presenterar klientcertifikatet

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

## Begränsningar

- Dra och släpp stöds inte på Wayland.
- Dra och släpp fungerar bara i den fokuserade bufferten.
- När du ansluter via soju skickas inte filhostar från uppströmsservrar vidare till underordnade nätverk. Soju stöder inte vidarebefordran av `FILEHOST`-ISUPPORT-token från uppströmsservrar (se [soju#374](https://codeberg.org/emersion/soju/issues/374)). Du kan sätta [`filehost.override_url`](sv-Servers#override_url) för att komma runt det.

## Konfigurationsreferens

- [Servers: filehost](sv-Servers#filehost): filehostkonfiguration per server
- [File Upload](sv-File-Upload): globala filehostinställningar
