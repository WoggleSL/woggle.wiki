# Gem adgangskoder i en fil

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Storing-Passwords-in-a-File)

Hvis du har brug for at committe din konfigurationsfil til et offentligt repositorium, kan du af sikkerhedshensyn gemme dine adgangskoder i separate filer.

> [!NOTE]
> Som standard bruges kun den første linje i filen som adgangskode.  Hvis et linjeskift skal være med i adgangskoden, skal den tilsvarende `*_file_first_line_only`-indstilling sættes til `false`.  F.eks. sæt `sasl.plain.password_file_first_line_only` til `false`, hvis adgangskoden i `sasl.plain.password_file` indeholder et linjeskift.

> [!TIP]
> Windows-stier bør som regel angives som literal-strenge (f.eks. `'C:\Users\Default\'`), ellers skal mappeseparatorerne escapes (f.eks. `"C:\\Users\\Default\\"`).

## Eksempler

Brug af en fil til SASL PLAIN-godkendelse:

```toml
[servers.liberachat]
server = "irc.libera.chat"

nickname = "foobar"
sasl.plain.username = "foobar"
sasl.plain.password_file = "~/.config/woggle/password"

channels = ["#woggle"]
```

Brug af en fil til nick-adgangskodegodkendelse med NickServ:

```toml
[servers.liberachat]
server = "irc.libera.chat"

nickname = "foobar"
nick_password_file = "~/.config/woggle/password"

channels = ["#woggle"]
```
