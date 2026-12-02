# Filöverföring

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-File-Transfer)

Konfigurationsalternativ för filöverföring.

## `enabled`

Styr om filöverföringar visas i gränssnittet (t.ex. om förfrågningar om
filöverföring visas och om alternativ för filöverföring finns i menyerna).

```toml
# Type: boolean
# Values: true, false
# Default: true

[file_transfer]
enabled = true
```

<a name="save-directory"></a>
## `save_directory`

Standardmapp att spara filer i. Om den inte är satt visas en fildialog. [^1] [^2]

```toml
# Type: string
# Values: any string
# Default: not set

[file_transfer]
save_directory = "/Users/woggle/Downloads"
```

> [!TIP]
> Flatpak-användare måste ge åtkomst till sökvägen i `save_directory`:
>
> ```bash
> flatpak override --user --filesystem=~/Downloads io.github.WoggleSL.Woggle
> ```
>
> Fler Flatpak-tips finns i den här [guiden](sv-Flatpak-Tips#åtkomst-till-filsystemet-för-filöverföringar).

## `passive`

Om värdet är true agerar Woggle som "klient" i överföringen. Kräver att den andra användaren agerar [server](#server).

```toml
# Type: boolean
# Values: true, false
# Default: true

[file_transfer]
passive = true
```

## `timeout`

Tid (i sekunder) att vänta innan en överföring som väntar på att accepteras avbryts.

```toml
# Type: integer
# Values: any non-negative integer
# Default: 300

[file_transfer]
timeout = 300
```

## `send_completion_message`

Om värdet är true skickas ett PRIVMSG till den andra användaren när en filöverföring är klar
(med filnamn och SHA-256-checksumma).

```toml
# Type: boolean
# Values: true, false
# Default: true

[file_transfer]
send_completion_message = true
```

## `auto_accept`

Konfiguration för att automatiskt godta inkommande filöverföringar.

### `enabled`

Om värdet är true godtas inkommande filöverföringar automatiskt. Kräver att `save_directory` är satt.

```toml
# Type: boolean
# Values: true, false
# Default: false

[file_transfer.auto_accept]
enabled = false
```

### `nicks`

Godta automatiskt inkommande filöverföringar från de här nicken.
Observera att `auto_accept` måste vara aktiverat.

```toml
# Type: array of strings
# Values: array of any strings
# Default: []

[file_transfer.auto_accept]
nicks = ["nick1", "nick2"]
```

### `masks`

Godta automatiskt inkommande filöverföringar som matchar de här maskerna. Matchningen sker mot det fullständiga nicket (alltså nick, användarnamn och värdnamn i formatet `nickname!username@hostname`). Observera att `auto_accept` måste vara aktiverat.

> [!TIP]
> Använd flerradiga literala toml-strängar `'''\bfoo'd\b'''` när du skriver ett reguljärt uttryck. Då slipper du
> skriva escape-tecken. Du kan också använda en literal sträng `'\bfoo\b'`, men då kan du inte ha `'` inuti strängen.
>
> Utan literala strängar hade du behövt skriva ovanstående som `"\\bfoo'd\\b"`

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

Den här sektionen är **obligatorisk** om [passive är true](#passive). Den ena sidan i filöverföringen måste
agera "server", som den andra användaren ansluter till för att skapa en anslutning.

### `public_address`

Adress som annonseras till den andra användaren att ansluta till.

```toml
# Type: string
# Values: any string
# Default: not set

[file_transfer.server]
public_address = "<some ip>"
```

### `bind_address`

Adress att binda till när anslutningar tas emot.

```toml
# Type: string
# Values: any string
# Default: not set

[file_transfer.server]
bind_address = "<some ip>"
```

### `bind_port_first`

Första porten i det portintervall som ska bindas.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[file_transfer.server]
bind_port_first = 1024
```

### `bind_port_last`

Sista porten i det portintervall som ska bindas.

```toml
# Type: integer
# Values: any non-negative integer
# Default: not set

[file_transfer.server]
bind_port_last = 5000
```

[^1]: Sökvägar i Windows bör oftast anges som literala strängar (t.ex. `'C:\Users\Default\'`), annars måste katalogseparatorerna skrivas med escape (t.ex. `"C:\\Users\\Default\\"`).

[^2]: Relativa sökvägar får konfigurationsmappen som prefix (om din config.toml ligger i `/home/me/.config/woggle/config.toml` omvandlas sökvägen `.passwd/libera` till `/home/me/.config/woggle/.passwd/libera`).
