# Filoverføring

*Oversatt fra [engelsk](no-File-Transfer). Rediger gjerne på GitHub.*

Innstillinger for filoverføring.

## `enabled`

Styrer om filoverføringer vises i brukergrensesnittet (f.eks. at forespørsler om
filoverføring vises og at valg for filoverføring finnes i menyer).

```toml
# Type: boolean
# Values: true, false
# Default: true

[file_transfer]
enabled = true
```

<a name="save-directory"></a>
## `save_directory`

Standardmappen filer lagres i. Hvis den ikke er satt, får brukeren en fildialog. [^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[file_transfer]
save_directory = "/Users/woggle/Downloads"
```

> [!TIP]
> Flatpak-brukere må gi tilgang til stien som er angitt i `save_directory`:
>
> ```bash
> flatpak override --user --filesystem=~/Downloads io.github.WoggleSL.Woggle
> ```
>
> For flere Flatpak-tips, se denne [guiden](no-Flatpak-Tips#tilgang-til-filsystemet-for-filoverføringer).

## `passive`

Hvis true, opptrer du som «klient» i overføringen. Krever at den andre brukeren opptrer som [server](#server).

```toml
# Type: boolean
# Values: true, false
# Default: true

[file_transfer]
passive = true
```

## `timeout`

Tid (i sekunder) å vente før en overføring som venter på å bli godtatt, avbrytes på grunn av tidsavbrudd.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 300

[file_transfer]
timeout = 300
```

## `send_completion_message`

Hvis true, sendes en PRIVMSG til den andre brukeren når en filoverføring er fullført
(med filnavnet og SHA-256-sjekksummen).

```toml
# Type: boolean
# Values: true, false
# Default: true

[file_transfer]
send_completion_message = true
```

## `auto_accept`

Innstillinger for å godta innkommende filoverføringer automatisk.

### `enabled`

Hvis true, godtas innkommende filoverføringer automatisk. Krever at `save_directory` er satt.

```toml
# Type: boolean
# Values: true, false
# Default: false

[file_transfer.auto_accept]
enabled = false
```

### `nicks`

Godta innkommende filoverføringer automatisk fra disse nickene.
Merk at `auto_accept` må være slått på.

```toml
# Type: array of strings
# Values: array of any strings
# Default: []

[file_transfer.auto_accept]
nicks = ["nick1", "nick2"]
```

### `masks`

Godta innkommende filoverføringer automatisk når de treffer disse maskene. Treffene sjekkes mot hele nickstrengen (altså nick, brukernavn og vertsnavn i formatet `nickname!username@hostname`). Merk at `auto_accept` må være slått på.

> [!TIP]
> Bruk TOMLs flerlinjede literale strenger `'''\bfoo'd\b'''` når du skriver et regex. Da slipper du å
> escape tegn. Du kan også bruke en literal streng `'\bfoo\b'`, men da kan du ikke bruke `'` inni strengen.
>
> Uten literale strenger måtte du skrevet det over som `"\\bfoo'd\\b"`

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

Denne seksjonen er **påkrevd** hvis [passive er true](#passive). Den ene siden i filoverføringen må
opptre som «server», som den andre brukeren kobler til for å opprette en forbindelse.

### `public_address`

Adressen som annonseres til den andre brukeren å koble til.

```toml
# Type: string
# Values: any string
# Default: not set

[file_transfer.server]
public_address = "<some ip>"
```

### `bind_address`

Adressen det skal bindes til når forbindelser godtas.

```toml
# Type: string
# Values: any string
# Default: not set

[file_transfer.server]
bind_address = "<some ip>"
```

### `bind_port_first`

Første port i portområdet det skal bindes til.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[file_transfer.server]
bind_port_first = 1024
```

### `bind_port_last`

Siste port i portområdet det skal bindes til.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[file_transfer.server]
bind_port_last = 5000
```

[^1]: Windows-stier bør vanligvis angis som literale strenger (f.eks. `'C:\Users\Default\'`). Ellers må katalogskilletegnene escapes (f.eks. `"C:\\Users\\Default\\"`).

[^2]: Relative stier får konfigurasjonsmappen som prefiks (altså: hvis du har config.toml i `/home/me/.config/woggle/config.toml`, blir stien `.passwd/libera` omgjort til `/home/me/.config/woggle/.passwd/libera`).
