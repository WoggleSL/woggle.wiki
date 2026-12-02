# Lagra lösenord i en fil

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Storing-Passwords-in-a-File)

Om du behöver checka in din konfigurationsfil i ett publikt repo kan du av säkerhetsskäl ha dina lösenord i separata filer.

> [!NOTE]
> Som standard används bara den första raden i filen som lösenord. Om lösenordet ska innehålla en radbrytning måste motsvarande inställning `*_file_first_line_only` sättas till `false`. Sätt t.ex. `sasl.plain.password_file_first_line_only` till `false` om lösenordet i `sasl.plain.password_file` innehåller en radbrytning.

> [!TIP]
> Sökvägar i Windows bör oftast anges som literala strängar (t.ex. `'C:\Users\Default\'`), annars måste katalogseparatorerna skrivas med escape (t.ex. `"C:\\Users\\Default\\"`).

## Exempel

Använda en fil för SASL PLAIN-autentisering:

```toml
[servers.liberachat]
server = "irc.libera.chat"

nickname = "foobar"
sasl.plain.username = "foobar"
sasl.plain.password_file = "~/.config/woggle/password"

channels = ["#woggle"]
```

Använda en fil för autentisering med nicklösenord hos NickServ:

```toml
[servers.liberachat]
server = "irc.libera.chat"

nickname = "foobar"
nick_password_file = "~/.config/woggle/password"

channels = ["#woggle"]
```
