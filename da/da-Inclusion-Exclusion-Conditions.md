# Inklusions-/eksklusionsbetingelser

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Inclusion-Exclusion-Conditions)

Inklusions-/eksklusionsbetingelser kan angives som lister af brugere, kanaler,
servere, [typer af serverbeskeder](da-Buffer#typer)
og/eller kombinerede kriterier. Et kombineret kriterium kan hver indeholde en bruger, kanal,
server og/eller [type af serverbesked](da-Buffer#typer), men matcher kun, hvis
**alle** matcher. Betingelserne er opfyldt, hvis **en vilkårlig** enkeltbetingelse
matcher.

Inklusionsbetingelser har forrang over eksklusionsbetingelser.

Du kan angive alle betingelser ved at sætte den til `"all"` eller `"*"`.

## Typer

| **Betingelsestype** | **Beskrivelse**                                                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `users`            | En liste af nicks.  Betingelserne gælder for beskeder sendt af eller queries med en bruger med et af de angivne nicks. |
| `channels`         | En liste af kanalnavne.  Betingelserne gælder for beskeder i en af de angivne kanaler.                               |
| `servers`          | En liste af servernavne.  Betingelserne gælder for alle beskeder på en af de angivne servere.                             |
| `server_messages`  | En liste af [typer af serverbeskeder](da-Buffer#typer). Betingelserne gælder for serverbeskeder af en af de angivne typer. |
| `criteria`         | Hvert kriterium i listen kan have en angivet `user`, `users`, `channel`, `channels`, `server` og/eller `server_message`. Alle angivne felter skal matche, for at kriteriet matcher. |

## Eksempler

Dette eksempel udelukker alle beskeder i `#woggle` undtagen beskeder fra
`GH-Bot`.

```toml
include = { users = ["GH-Bot"] }
exclude = { channels = ["#woggle"] }
```

Dette eksempel udelukker beskeder fra `GH-Bot` og `ChanServ` i `#woggle`.

```toml
exclude = { criteria = [{ channel = "#woggle", user = "GH-Bot" }, { channel = "#woggle", user = "ChanServ" }] }
```

En almindelig TOML-tabel kan gøre det lettere at læse, som i dette eksempel,
der udelukker notifikationer om highlights fra `GH-Bot` og `ChanServ` i `#woggle`.

```toml
[notifications.highlight.exclude]
criteria = [{ channel = "#woggle", user = "GH-Bot" }, 
            { channel = "#woggle", user = "ChanServ" }]
```

Dette eksempel slår ulæst-indikatorer fra i en larmende kanal, men viser stadig
highlight-indikatorer, når du bliver nævnt. Se
[ulæst-indikatorer i sidebaren](da-Sidebar#exclude).

```toml
[sidebar.unread_indicator]
exclude = { channels = ["#noisy-channel"] }
```

Hvis du også vil skjule highlight-indikatorer, så sæt de samme betingelser på `highlight_exclude`:

```toml
[sidebar.unread_indicator]
exclude = { channels = ["#noisy-channel"] }
highlight_exclude = { channels = ["#noisy-channel"] }
```

Dette eksempel udelukker beskeder i `#woggle` kun på serveren `libera`.

```toml
exclude = { criteria = [{ channel = "#woggle", server = "libera" }] }
```

Dette eksempel udelukker beskeder på alle servere undtagen `libera`.

```toml
include = { servers = ["libera"] }
exclude = "all"
```
