# Filoverførsel

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-File-Transfer)

Konfigurationsindstillinger for filoverførsel.

## `enabled`

Styr, om filoverførsler vises i brugerfladen (f.eks. vises anmodninger om filoverførsel,
og muligheder for filoverførsel vises i menuer osv.).

```toml
# Type: boolean
# Values: true, false
# Default: true

[file_transfer]
enabled = true
```

<a name="save-directory"></a>
## `save_directory`

Standardmappe, som filer gemmes i. Hvis den ikke er sat, vises en fildialog for brugeren. [^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[file_transfer]
save_directory = "/Users/woggle/Downloads"
```

> [!TIP]
> Flatpak-brugere skal give adgang til den angivne sti i `save_directory`:
>
> ```bash
> flatpak override --user --filesystem=~/Downloads io.github.WoggleSL.Woggle
> ```
>
> Flere Flatpak-tips findes i denne [guide](da-Flatpak-Tips#filsystemadgang-til-filoverførsler).

## `passive`

Hvis den er sand, optræder Woggle som «klient» ved overførslen. Kræver, at den anden bruger optræder som [server](#server).

```toml
# Type: boolean
# Values: true, false
# Default: true

[file_transfer]
passive = true
```

## `timeout`

Tid (i sekunder), der ventes, før en overførsel, der afventer accept, timer ud.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 300

[file_transfer]
timeout = 300
```

## `send_completion_message`

Hvis den er sand, sendes en PRIVMSG til den anden bruger, når en filoverførsel er gennemført
(med filnavn og SHA-256-kontrolsum).

```toml
# Type: boolean
# Values: true, false
# Default: true

[file_transfer]
send_completion_message = true
```

## `auto_accept`

Konfiguration af automatisk accept af indgående filoverførsler.

### `enabled`

Hvis den er sand, accepteres indgående filoverførsler automatisk. Kræver, at `save_directory` er sat.

```toml
# Type: boolean
# Values: true, false
# Default: false

[file_transfer.auto_accept]
enabled = false
```

### `nicks`

Accepter automatisk indgående filoverførsler fra disse nicks.
Bemærk, at `auto_accept` skal være aktiveret.

```toml
# Type: array of strings
# Values: array of any strings
# Default: []

[file_transfer.auto_accept]
nicks = ["nick1", "nick2"]
```

### `masks`

Accepter automatisk indgående filoverførsler, der matcher disse masker. Der matches mod det fulde nick (dvs. nick, brugernavn og værtsnavn i formatet `nickname!username@hostname`). Bemærk, at `auto_accept` skal være aktiveret.

> [!TIP]
> Brug toml-literal-strenge over flere linjer `'''\bfoo'd\b'''`, når du skriver et regulært udtryk. Det giver dig mulighed for at skrive udtrykket uden
> escaping. Du kan også bruge en literal streng `'\bfoo\b'`, men så kan du ikke bruge `'` inde i strengen.
>
> Uden literal-strenge skulle du skrive ovenstående som `"\\bfoo'd\\b"`

```toml
# Type: array of strings
# Values: array of any strings
# Default: []

[file_transfer.auto_accept]
masks = [
    '''nick!ident@example\.com''',
    '''.*@foobar\.com'''
]
```

## `server`

Dette afsnit er **påkrævet**, hvis [passive er sand](#passive). Den ene side af filoverførslen skal
fungere som «server», som den anden bruger forbinder til for at oprette en forbindelse.

### `public_address`

Adresse, der annonceres til den anden bruger som adressen at forbinde til.

```toml
# Type: string
# Values: any string
# Default: not set

[file_transfer.server]
public_address = "<some ip>"
```

### `bind_address`

Adresse, der bindes til, når forbindelser accepteres.

```toml
# Type: string
# Values: any string
# Default: not set

[file_transfer.server]
bind_address = "<some ip>"
```

### `bind_port_first`

Første port i det portinterval, der bindes til.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[file_transfer.server]
bind_port_first = 1024
```

### `bind_port_last`

Sidste port i det portinterval, der bindes til.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[file_transfer.server]
bind_port_last = 5000
```

[^1]: Windows-stier bør som regel angives som literal-strenge (f.eks. `'C:\Users\Default\'`), ellers skal mappeseparatorerne escapes (f.eks. `"C:\\Users\\Default\\"`).

[^2]: Relative stier får konfigurationsmappen som præfiks (dvs. hvis du har din config.toml i `/home/me/.config/woggle/config.toml`, bliver stien `.passwd/libera` omdannet til `/home/me/.config/woggle/.passwd/libera`).
