# Kommandoer

*Oversatt fra [engelsk](no-Commands). Rediger gjerne på GitHub.*

Kommandoer i Woggle starter med `/`.

- [Kommandoer](#kommandoer)
  - [Eksempel](#eksempel)
  - [Typer](#typer)

## Eksempel

```sh
/me says hello!
```

## Typer

Woggle prøver først å kjøre kommandoene under, og sender den til slutt rett til serveren.
Argumentene til en kommando vises i [verktøytips](no-Tooltips), og de som er merket med `*` viser et ekstra verktøytips med argumentspesifikk informasjon når du holder musepekeren over.

Du kan sette opp egne kommandoaliaser i [`buffer.commands.aliases`](no-Buffer#aliases).
Aliaser løses opp før innebygde kommandoer og har forrang når de har samme navn.

| Kommando        | Alias        | Beskrivelse                                                                              |
| --------------- | ------------ | ---------------------------------------------------------------------------------------- |
| `away`          |              | Merk deg selv som borte. Hvis du allerede er borte, fjernes statusen                     |
| `chathistory`   |              | Hent meldingshistorikk[^5]                                                               |
| `clear`         |              | Tøm meldingshistorikken i den aktive bufferen                                            |
| `cleartopic`    | `ct`         | Tøm emnet (topic) i en kanal[^1]                                                         |
| `connect`       |              | Koble til en server, angitt med URL, eller til den aktive serveren hvis den er frakoblet[^8] |
| `ctcp`          |              | Client-To-Client-forespørsler[^2]                                                        |
| `delay`         |              | Vent det angitte antallet sekunder[^7]                                                   |
| `detach`        |              | Skjul kanalen, men la bouncerens forbindelse til kanalen være aktiv[^5][^6]              |
| `exec`          |              | Kjør en lokal skallkommando og send første linje fra stdout til den aktive bufferen[^11] |
| `format`        | `f`          | Formater tekst med markdown og farger                                                    |
| `format-me`     |              | Send en handling med markdown og farger                                                  |
| `format-msg`    |              | Åpne et pane med et mål og send eventuelt en melding med markdown og farger              |
| `format-notice` |              | Send en notice til et mål med markdown og farger                                         |
| `hop`           | `rejoin`     | Forlat den aktive kanalen og gå inn i en ny                                              |
| `join`          | `j`          | Gå inn i kanal(er), eventuelt med nøkkel/nøkler[^9][^10]                                 |
| `kick`          |              | Kick en bruker ut av en kanal[^1]                                                        |
| `knock`         |              | Be om en invitasjon til en kanal som krever invitasjon[^5]                               |
| `list`          |              | List kanaler på serveren[^5]                                                             |
| `me`            | `describe`   | Send en handlingsmelding til kanalen                                                     |
| `mode`          | `m`          | Sett modus (mode) på en kanal, eller hent gjeldende moduser[^3]                          |
| `monitor`       |              | System som varsler når brukere kommer på nett eller går av nett[^5]                      |
| `motd`          |              | Be om dagens melding (MOTD)                                                              |
| `msg`           | `query`      | Åpne et pane med et mål og send eventuelt en melding                                     |
| `nick`          |              | Bytt nick på den aktive serveren                                                         |
| `notice`        |              | Send en notice til et mål                                                                |
| `part`          | `leave`      | Forlat og lukk kanal(er)/query(er), eventuelt med en begrunnelse [^4]                    |
| `plain`         | `p`          | Send tekst med markdown og farger avslått                                                |
| `plain-me`      |              | Send en handling med markdown og farger avslått                                          |
| `plain-msg`     |              | Åpne et pane med et mål og send eventuelt en melding med markdown og farger avslått      |
| `plain-notice`  |              | Send en notice til et mål med markdown og farger avslått                                 |
| `quit`          | `disconnect` | Koble fra serveren, eventuelt med en begrunnelse                                         |
| `raw`           |              | Send data til serveren uten å endre dem                                                  |
| `reconnect`     |              | Koble til den aktive serveren på nytt hvis den er frakoblet                              |
| `search`        |              | Åpne Search-bufferen, eventuelt med søk etter den oppgitte teksten                       |
| `setname`       |              | Endre ekte navn (realname)[^5]                                                           |
| `sysinfo`       |              | Send systeminformasjon (OS, CPU, minne, GPU, oppetid)                                    |
| `topic`         | `t`          | Hent emnet (topic) i en kanal eller sett et nytt[^1]                                     |
| `upload`        |              | Last opp en fil til serverens filehost[^12]                                              |
| `whois`         |              | Hent informasjon om bruker(e) fra en bestemt server[^13]                                 |

[^1]: Argumentet `channel` kan utelates i en kanalbuffer, og gjelder da kanalen i bufferen.
[^2]: Argumentet `nick` kan utelates i en querybuffer, og gjelder da den andre brukeren i bufferen.
[^3]: Argumentet `target` kan utelates. I en kanalbuffer gjelder det kanalen i bufferen, i en querybuffer den andre brukeren i bufferen, og i en serverbuffer din egen bruker.
[^4]: Argumentet `targets` kan utelates. I en kanal- eller querybuffer gjelder det den aktive bufferen.
[^5]: Kommandoen må støttes av bouncer/server for å kunne kjøres. Hvis den ikke støttes, vises den ikke i kommandovelgeren.
[^6]: Se [soju](https://soju.im/)s [dokumentasjon om å løsrive seg fra kanaler](https://man.sr.ht/chat.sr.ht/bouncer-usage.md#detaching-from-channels) for mer informasjon.
[^7]: Kan bare brukes i [on_connect](no-Servers#on_connect).
[^8]: Forbindelser du oppretter huskes ikke etter at Woggle avsluttes (Woggle kobler ikke til igjen neste gang det starter). Legg forbindelsesinformasjonen til i [servers](no-Servers)-seksjonen i konfigurasjonsfilen.
[^9]: Kanaler du går inn i huskes ikke etter at Woggle avsluttes (Woggle går ikke inn i kanalene igjen neste gang det starter). Legg kanalinformasjonen til i [`channels`-innstillingen for serveren](no-Servers#channels) i konfigurasjonsfilen.
[^10]: Hvis du ikke er med i kanalen i bufferen, kan argumentet `chanlist` utelates, og gjelder da kanalen i bufferen.
[^11]: Kommandoen kjøres lokalt med `sh -c` på Unix-lignende systemer og `cmd /C` på Windows. Bare den første linjen som ikke er tom i stdout brukes. Hvis den linjen starter med `/`, behandles den som en kommando, ellers sendes den som en vanlig melding. `/exec` er avslått som standard og må slås på eksplisitt i [`buffer.commands.exec`](no-Buffer#exec).
[^12]: Krever at serveren annonserer `soju.im/filehost`, eller at [`filehost.override`](no-Servers#filehost) er satt.
[^13]: Servervariabelen viser til serveren som skal spørres, og kan settes til nicken det spørres om for å velge server automatisk. F.eks. hvis du er på Libera chat og vil kjøre WHOIS på `hunter2`, prøver `/whois hunter2 hunter2` å kjøre `/whois zinc.libera.chat hunter2`
