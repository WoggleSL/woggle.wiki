# Lagre passord i en fil

*Oversatt fra [engelsk](no-Storing-Passwords-in-a-File). Rediger gjerne på GitHub.*

Hvis du må sjekke inn konfigurasjonsfilen i et offentlig repo, kan du av sikkerhetshensyn ha passordene i egne filer.

> [!NOTE]
> Som standard brukes bare den første linjen i filen som passord. Hvis passordet må inneholde et linjeskift, må den tilhørende `*_file_first_line_only`-innstillingen settes til `false`. Sett for eksempel `sasl.plain.password_file_first_line_only` til `false` hvis passordet i `sasl.plain.password_file` inneholder et linjeskift.

> [!TIP]
> Stier på Windows bør vanligvis angis som literale strenger (f.eks. `'C:\Users\Default\'`). Ellers må katalogskilletegnene escapes (f.eks. `"C:\\Users\\Default\\"`).

## Eksempler

Bruke en fil til SASL PLAIN-autentisering:

```toml
[servers.liberachat]
server = "irc.libera.chat"

nickname = "foobar"
sasl.plain.username = "foobar"
sasl.plain.password_file = "~/.config/woggle/password"

channels = ["#woggle"]
```

Bruke en fil til nickpassord-autentisering med NickServ:

```toml
[servers.liberachat]
server = "irc.libera.chat"

nickname = "foobar"
nick_password_file = "~/.config/woggle/password"

channels = ["#woggle"]
```
