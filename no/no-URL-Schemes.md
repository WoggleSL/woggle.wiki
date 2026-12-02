# URL-skjemaer

*Oversatt fra [engelsk](no-URL-Schemes). Rediger gjerne på GitHub.*

Woggle kjenner igjen flere URL-skjemaer.

## IRC og IRCS

IRC-URL-skjemaet brukes til å opprette en ny forbindelse til en server.  
Formatet bygger på [URI-syntaksen](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier#Syntax).

## Format

```url
<scheme>://<server>:<port>/[#channel[,#channel]]
```

| Nøkkel    | Beskrivelse                                                    |
| --------- | -------------------------------------------------------------- |
| `scheme`  | Kan være `irc` eller `ircs`. TLS er på hvis det er `ircs`.     |
| `server`  | Adressen til serveren. F.eks. `irc.libera.chat`.               |
| `port`    | Valgfri. Standard er `6667` (for `irc`) eller `6697` (for `ircs`). |
| `channel` | Valgfri. Liste over kanaler, skilt med komma.                  |

### Eksempler

Under er noen eksempler på URL-er.

- **Koble til Libera:**  
  [ircs://irc.libera.chat](ircs://irc.libera.chat)

- **Koble til Libera og gå inn i #woggle:**  
  [ircs://irc.libera.chat/#woggle](ircs://irc.libera.chat/#halloy)

- **Koble til OFTC på port 9999 og gå inn i #oftc og #asahi-dev:**  
  [ircs://irc.oftc.net:9999/#oftc,#asahi-dev](ircs://irc.oftc.net:9999/#oftc,#asahi-dev)

- **Koble til 2600net på port 6697 og gå inn i #2600 og #woggle:**  
  [ircs://irc.scuttled.net:6697/#2600,#woggle](ircs://irc.scuttled.net:6697/#2600,#halloy)

## Woggle

Skjemaet `halloy://` brukes til å importere temaer.
Syntaksen er `halloy:///theme?e=base64EncodedThemeData`.

En liste over temaer laget av fellesskapet finner du på <https://themes.halloy.chat/>.
