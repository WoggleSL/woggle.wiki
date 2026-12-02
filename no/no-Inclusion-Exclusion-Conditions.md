# Inkluderings- og ekskluderingsbetingelser

*Oversatt fra [engelsk](no-Inclusion-Exclusion-Conditions). Rediger gjerne på GitHub.*

Inkluderings- og ekskluderingsbetingelser kan angis med lister over brukere, kanaler,
servere, [typer servermeldinger](no-Buffer#typer)
og/eller kombinerte kriterier. Et kombinert kriterium kan inneholde en bruker, kanal,
server og/eller [type
servermelding](no-Buffer#typer), men treffer bare hvis
**alle** treffer. Betingelsene er oppfylt hvis **en hvilken som helst** enkeltbetingelse
treffer.

Inkluderingsbetingelser har forrang over ekskluderingsbetingelser.

Du kan angi alle betingelser ved å sette verdien til `"all"` eller `"*"`.

## Typer

| **Betingelsestype** | **Beskrivelse**                                                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `users`            | En liste med nicker. Betingelsene gjelder meldinger sendt av, eller queries med, en bruker med en av de angitte nickene. |
| `channels`         | En liste med kanalnavn. Betingelsene gjelder meldinger i en av de angitte kanalene.                               |
| `servers`          | En liste med servernavn. Betingelsene gjelder alle meldinger på en av de angitte serverne.                             |
| `server_messages`  | En liste med [typer servermeldinger](no-Buffer#typer). Betingelsene gjelder servermeldinger av en av de angitte typene. |
| `criteria`         | Hvert kriterium i listen kan ha `user`, `users`, `channel`, `channels`, `server` og/eller `server_message`. Alle oppgitte felt må treffe for at kriteriet skal treffe. |

## Eksempler

Dette eksempelet ekskluderer alle meldinger i `#woggle`, bortsett fra meldinger fra
`GH-Bot`.

```toml
include = { users = ["GH-Bot"] }
exclude = { channels = ["#woggle"] }
```

Dette eksempelet ekskluderer meldinger fra `GH-Bot` og `ChanServ` i `#woggle`.

```toml
exclude = { criteria = [{ channel = "#woggle", user = "GH-Bot" }, { channel = "#woggle", user = "ChanServ" }] }
```

En vanlig TOML-tabell kan gjøre det lettere å lese, som i dette eksempelet som
ekskluderer varsler for highlights fra `GH-Bot` og `ChanServ` i `#woggle`.

```toml
[notifications.highlight.exclude]
criteria = [{ channel = "#woggle", user = "GH-Bot" }, 
            { channel = "#woggle", user = "ChanServ" }]
```

Dette eksempelet demper indikatorene for uleste meldinger i en bråkete kanal, men viser
fortsatt highlight-indikatorer når du blir nevnt. Se
[indikatorer for uleste i sidefeltet](no-Sidebar#exclude).

```toml
[sidebar.unread_indicator]
exclude = { channels = ["#noisy-channel"] }
```

For å skjule highlight-indikatorer også setter du de samme betingelsene på `highlight_exclude`:

```toml
[sidebar.unread_indicator]
exclude = { channels = ["#noisy-channel"] }
highlight_exclude = { channels = ["#noisy-channel"] }
```

Dette eksempelet ekskluderer meldinger i `#woggle` bare på serveren `libera`.

```toml
exclude = { criteria = [{ channel = "#woggle", server = "libera" }] }
```

Dette eksempelet ekskluderer meldinger på alle servere unntatt `libera`.

```toml
include = { servers = ["libera"] }
exclude = "all"
```
