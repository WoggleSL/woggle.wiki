# URL-scheman

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-URL-Schemes)

Woggle kan känna igen olika URL-scheman.

## IRC och IRCS

URL-schemat IRC används för att skapa en ny anslutning till en server.  
Formatet bygger på [URI-syntaxen](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier#Syntax).

## Format

```url
<scheme>://<server>:<port>/[#channel[,#channel]]
```

| Nyckel    | Beskrivning                                                    |
| --------- | -------------------------------------------------------------- |
| `scheme`  | Kan vara `irc` eller `ircs`. TLS är på om det är `ircs`.       |
| `server`  | Serverns adress. T.ex. `irc.libera.chat`.                      |
| `port`    | Valfri. Standard är `6667` (för `irc`) eller `6697` (för `ircs`). |
| `channel` | Valfri. Lista med kanaler, separerade med komma.               |

### Exempel

Här är några exempel på URL:er.

- **Anslut till Libera:**  
  [ircs://irc.libera.chat](ircs://irc.libera.chat)

- **Anslut till Libera och gå in i #woggle:**  
  [ircs://irc.libera.chat/#woggle](ircs://irc.libera.chat/#halloy)

- **Anslut till OFTC på port 9999 och gå in i #oftc och #asahi-dev:**  
  [ircs://irc.oftc.net:9999/#oftc,#asahi-dev](ircs://irc.oftc.net:9999/#oftc,#asahi-dev)

- **Anslut till 2600net på port 6697 och gå in i #2600 och #woggle:**  
  [ircs://irc.scuttled.net:6697/#2600,#woggle](ircs://irc.scuttled.net:6697/#2600,#halloy)

## Woggle

Schemat `halloy://` används för att importera teman.
Syntaxen för det är `halloy:///theme?e=base64EncodedThemeData`.

En lista med teman som communityn har skapat finns på <https://themes.halloy.chat/>.
