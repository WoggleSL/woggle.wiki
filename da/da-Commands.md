# Kommandoer

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Commands)

Kommandoer i Woggle har `/` foran.

- [Kommandoer](#kommandoer)
  - [Eksempel](#eksempel)
  - [Typer](#typer)

## Eksempel

```sh
/me says hello!
```

## Typer

Woggle prøver først at køre nedenstående kommandoer og sender den til sidst direkte til serveren.
Argumenterne til en kommando vises i [værktøjstip](da-Tooltips), og dem, der er markeret med en `*`, viser et ekstra værktøjstip med argumentspecifik information, når du holder musen over.

Du kan konfigurere egne kommandoaliasser i [`buffer.commands.aliases`](da-Buffer#aliases).
Aliasser løses før indbyggede kommandoer og har forrang, når de har samme navn.

| Kommando        | Alias        | Beskrivelse                                                                              |
| --------------- | ------------ | ---------------------------------------------------------------------------------------- |
| `away`          |              | Markér dig selv som væk. Hvis du allerede er væk, fjernes statussen                      |
| `chathistory`   |              | Hent beskedhistorik[^5]                                                                  |
| `clear`         |              | Ryd beskedhistorikken i den aktuelle buffer                                              |
| `cleartopic`    | `ct`         | Ryd en kanals emne[^1]                                                                   |
| `connect`       |              | Opret forbindelse til en server angivet med URL, eller den aktuelle server, hvis forbindelsen er afbrudt[^8] |
| `ctcp`          |              | Client-til-client-forespørgsler[^2]                                                      |
| `delay`         |              | Vent det angivne antal sekunder[^7]                                                      |
| `detach`        |              | Skjul kanalen, men lad bouncerens forbindelse til kanalen forblive aktiv[^5][^6]         |
| `exec`          |              | Kør en lokal shell-kommando og send den første linje af stdout til den aktuelle buffer[^11] |
| `format`        | `f`          | Formatér tekst med markdown og farver                                                    |
| `format-me`     |              | Send en handling (action) med markdown og farver                                         |
| `format-msg`    |              | Åbn en rude med en modtager og send eventuelt en besked med markdown og farver           |
| `format-notice` |              | Send en notice til en modtager med markdown og farver                                    |
| `hop`           | `rejoin`     | Forlad den aktuelle kanal og gå ind i en ny                                              |
| `join`          | `j`          | Gå ind i en eller flere kanaler med eventuelle nøgler[^9][^10]                           |
| `kick`          |              | Kick en bruger fra en kanal[^1]                                                          |
| `knock`         |              | Bed om en invitation til en kanal, der kun kan tilgås med invitation[^5]                 |
| `list`          |              | List kanaler på serveren[^5]                                                             |
| `me`            | `describe`   | Send en handlingsbesked (action) til kanalen                                             |
| `mode`          | `m`          | Sæt mode(s) på en kanal eller hent de aktuelle mode(s)[^3]                               |
| `monitor`       |              | System, der giver besked, når brugere går online/offline[^5]                             |
| `motd`          |              | Anmod om dagens besked (message of the day)                                              |
| `msg`           | `query`      | Åbn en rude med en modtager og send eventuelt en besked                                  |
| `nick`          |              | Skift dit nick på den aktuelle server                                                    |
| `notice`        |              | Send en notice til en modtager                                                           |
| `part`          | `leave`      | Forlad og luk kanal(er)/query(er) med en eventuel årsag [^4]                             |
| `plain`         | `p`          | Send tekst med markdown og farver slået fra                                              |
| `plain-me`      |              | Send en handling (action) med markdown og farver slået fra                               |
| `plain-msg`     |              | Åbn en rude med en modtager og send eventuelt en besked med markdown og farver slået fra |
| `plain-notice`  |              | Send en notice til en modtager med markdown og farver slået fra                          |
| `quit`          | `disconnect` | Afbryd forbindelsen til serveren med en eventuel årsag                                   |
| `raw`           |              | Send data til serveren uden at ændre det                                                 |
| `reconnect`     |              | Opret forbindelse igen til den aktuelle server, hvis forbindelsen er afbrudt             |
| `search`        |              | Åbn søgebufferen, eventuelt med søgning efter den angivne tekst                          |
| `setname`       |              | Skift dit rigtige navn (realname)[^5]                                                    |
| `sysinfo`       |              | Send systemoplysninger (OS, CPU, hukommelse, GPU, oppetid)                               |
| `topic`         | `t`          | Hent en kanals emne eller sæt et nyt emne[^1]                                            |
| `upload`        |              | Upload en fil med serverens filhost[^12]                                                 |
| `whois`         |              | Hent oplysninger om bruger(e) fra en bestemt server[^13]                                 |

[^1]: Argumentet `channel` kan udelades, når det bruges i en kanalbuffer, så kanalen i bufferen bruges.
[^2]: Argumentet `nick` kan udelades, når det bruges i en query-buffer, så den anden bruger i bufferen bruges.
[^3]: Argumentet `target` kan udelades; i en kanalbuffer bruges kanalen i bufferen, i en query-buffer bruges den anden bruger i bufferen, og i en serverbuffer bruges din egen bruger.
[^4]: Argumentet `targets` kan udelades; i en kanal- eller query-buffer bruges den aktuelle buffer.
[^5]: Kommandoen skal understøttes af bouncer/server for at kunne udføres; hvis den ikke understøttes, vises kommandoen ikke i kommandovælgeren.
[^6]: Se [soju](https://soju.im/)s [dokumentation om at detache fra kanaler](https://man.sr.ht/chat.sr.ht/bouncer-usage.md#detaching-from-channels) for mere information.
[^7]: Kan kun bruges i [on_connect](da-Servers#on_connect).
[^8]: Forbindelser, der oprettes, huskes ikke efter Woggle er lukket (dvs. næste gang Woggle startes, oprettes forbindelsen ikke igen).  Tilføj forbindelsesoplysningerne til afsnittet [servers](da-Servers) i konfigurationsfilen.
[^9]: Kanaler, du går ind i, huskes ikke efter Woggle er lukket (dvs. næste gang Woggle startes, går den ikke ind i kanalerne igen).  Tilføj kanaloplysningerne til [kanalindstillingen for serveren](da-Servers#channels) i konfigurationsfilen.
[^10]: Hvis du ikke er i kanalen i bufferen, kan argumentet `chanlist` udelades, så kanalen i bufferen bruges.
[^11]: Kommandoen udføres lokalt med `sh -c` på Unix-lignende systemer og `cmd /C` på Windows. Kun den første ikke-tomme linje af stdout bruges. Hvis den linje starter med `/`, behandles den som en kommando; ellers sendes den som en almindelig besked. `/exec` er slået fra som standard og skal aktiveres udtrykkeligt i [`buffer.commands.exec`](da-Buffer#exec).
[^12]: Kræver, at serveren annoncerer `soju.im/filehost`, eller at [`filehost.override`](da-Servers#filehost) er sat.
[^13]: Servervariablen angiver den server, der skal forespørges, og kan sættes til det nick, der slås op, for automatisk at vælge serveren. F.eks. hvis du er på Libera chat og vil køre WHOIS på `hunter2`, vil `/whois hunter2 hunter2` prøve `/whois zinc.libera.chat hunter2`
