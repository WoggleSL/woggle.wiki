# URL-skemaer

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-URL-Schemes)

Woggle kan genkende forskellige URL-skemaer.

## IRC og IRCS

IRC-URL-skemaet bruges til at oprette en ny forbindelse til en server.
Formatet er baseret på [URI-syntaksen](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier#Syntax).

## Format

```url
<scheme>://<server>:<port>/[#channel[,#channel]]
```

| Nøgle     | Beskrivelse                                                    |
| --------- | -------------------------------------------------------------- |
| `scheme`  | Kan være `irc` eller `ircs`. TLS er aktiveret, hvis det er `ircs`. |
| `server`  | Serverens adresse. F.eks.: `irc.libera.chat`.                  |
| `port`    | Valgfri. Standard er `6667` (ved `irc`) eller `6697` (ved `ircs`). |
| `channel` | Valgfri. Liste af kanaler, adskilt af komma.                   |

### Eksempler

Herunder er nogle få URL-eksempler.

- **Forbind til Libera:**
  [ircs://irc.libera.chat](ircs://irc.libera.chat)

- **Forbind til Libera og gå ind i #woggle:**
  [ircs://irc.libera.chat/#woggle](ircs://irc.libera.chat/#halloy)

- **Forbind til OFTC på port 9999 og gå ind i #oftc og #asahi-dev:**
  [ircs://irc.oftc.net:9999/#oftc,#asahi-dev](ircs://irc.oftc.net:9999/#oftc,#asahi-dev)

- **Forbind til 2600net på port 6697 og gå ind i #2600 og #woggle:**
  [ircs://irc.scuttled.net:6697/#2600,#woggle](ircs://irc.scuttled.net:6697/#2600,#halloy)

## Woggle

Skemaet `halloy://` bruges til at importere temaer.
Syntaksen for det er `halloy:///theme?e=base64EncodedThemeData`.

En liste over temaer lavet af fællesskabet findes på <https://themes.halloy.chat/>.
