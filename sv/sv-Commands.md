# Kommandon

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Commands)

Kommandon i Woggle inleds med `/`.

- [Kommandon](#kommandon)
  - [Exempel](#exempel)
  - [Typer](#typer)

## Exempel

```sh
/me says hello!
```

## Typer

Woggle försöker först köra kommandona nedan, och skickar det sedan direkt till servern om inget passar.
Argumenten för ett kommando visas i [verktygstips](sv-Tooltips), och de som är markerade med `*` visar ett extra verktygstips med information om just det argumentet när du håller muspekaren över.

Du kan ställa in egna kommandoalias i [`buffer.commands.aliases`](sv-Buffer#aliases).
Alias tolkas före inbyggda kommandon och går först om de har samma namn.

| Kommando        | Alias        | Beskrivning                                                                              |
| --------------- | ------------ | ---------------------------------------------------------------------------------------- |
| `away`          |              | Markera dig som borta. Är du redan borta tas statusen bort                               |
| `chathistory`   |              | Hämta meddelandehistorik[^5]                                                             |
| `clear`         |              | Rensa meddelandehistoriken i den aktuella bufferten                                      |
| `cleartopic`    | `ct`         | Rensa ämnet i en kanal[^1]                                                               |
| `connect`       |              | Anslut till en server som anges med URL, eller till den aktuella servern om den är frånkopplad[^8] |
| `ctcp`          |              | Client-To-Client-förfrågningar[^2]                                                       |
| `delay`         |              | Vänta angivet antal sekunder[^7]                                                         |
| `detach`        |              | Dölj kanalen, men låt bouncerns anslutning till kanalen vara kvar[^5][^6]                |
| `exec`          |              | Kör ett lokalt skalkommando och skicka första raden av stdout till den aktuella bufferten[^11] |
| `format`        | `f`          | Formatera text med markdown och färger                                                   |
| `format-me`     |              | Skicka en handling med markdown och färger                                               |
| `format-msg`    |              | Öppna en ruta med ett mål och skicka ett valfritt meddelande med markdown och färger     |
| `format-notice` |              | Skicka en notice till ett mål med markdown och färger                                    |
| `hop`           | `rejoin`     | Lämna den aktuella kanalen och gå in i en ny                                             |
| `join`          | `j`          | Gå in i kanal(er) med valfria nyckel/nycklar[^9][^10]                                    |
| `kick`          |              | Kicka en användare från en kanal[^1]                                                     |
| `knock`         |              | Be om en inbjudan till en kanal som kräver inbjudan[^5]                                  |
| `list`          |              | Lista kanaler på servern[^5]                                                             |
| `me`            | `describe`   | Skicka ett handlingsmeddelande till kanalen                                              |
| `mode`          | `m`          | Ställ in mode i en kanal eller hämta de aktuella inställda mode[^3]                      |
| `monitor`       |              | System som meddelar när användare blir online/offline[^5]                                |
| `motd`          |              | Be om dagens meddelande (MOTD)                                                           |
| `msg`           | `query`      | Öppna en ruta med ett mål och skicka ett valfritt meddelande                             |
| `nick`          |              | Byt nick på den aktuella servern                                                         |
| `notice`        |              | Skicka en notice till ett mål                                                            |
| `part`          | `leave`      | Lämna och stäng kanal(er)/query med en valfri anledning [^4]                             |
| `plain`         | `p`          | Skicka text utan markdown och färger                                                     |
| `plain-me`      |              | Skicka en handling utan markdown och färger                                              |
| `plain-msg`     |              | Öppna en ruta med ett mål och skicka ett valfritt meddelande utan markdown och färger    |
| `plain-notice`  |              | Skicka en notice till ett mål utan markdown och färger                                   |
| `quit`          | `disconnect` | Koppla från servern med en valfri anledning                                              |
| `raw`           |              | Skicka data till servern utan att ändra det                                              |
| `reconnect`     |              | Anslut igen till den aktuella servern om den är frånkopplad                              |
| `search`        |              | Öppna sökbufferten, eventuellt med en sökning efter angiven text                         |
| `setname`       |              | Ändra ditt riktiga namn (realname)[^5]                                                   |
| `sysinfo`       |              | Skicka systeminformation (OS, CPU, minne, GPU, drifttid)                                 |
| `topic`         | `t`          | Hämta ämnet i en kanal eller sätt ett nytt[^1]                                           |
| `upload`        |              | Ladda upp en fil till serverns filhost[^12]                                              |
| `whois`         |              | Hämta information om användare från en viss server[^13]                                  |

[^1]: Argumentet `channel` kan utelämnas i en kanalbuffert, då gäller kanalen i bufferten.
[^2]: Argumentet `nick` kan utelämnas i en querybuffert, då gäller den andra användaren i bufferten.
[^3]: Argumentet `target` kan utelämnas. I en kanalbuffert gäller då kanalen i bufferten, i en querybuffert den andra användaren i bufferten och i en serverbuffert din egen användare.
[^4]: Argumentet `targets` kan utelämnas. I en kanal- eller querybuffert gäller då den aktuella bufferten.
[^5]: Kommandot måste stödjas av bouncern/servern för att fungera. Om det inte stöds visas det inte i kommandovalet.
[^6]: Se [soju](https://soju.im/)s [dokumentation om att koppla loss från kanaler](https://man.sr.ht/chat.sr.ht/bouncer-usage.md#detaching-from-channels) för mer information.
[^7]: Kan bara användas i [on_connect](sv-Servers#on_connect).
[^8]: Anslutningar som görs kommer inte ihåg efter att du avslutat Woggle (nästa gång du startar Woggle görs inte anslutningen om). Lägg till anslutningsinformationen i sektionen [servers](sv-Servers) i konfigurationsfilen.
[^9]: Kanaler du går in i kommer inte ihåg efter att du avslutat Woggle (nästa gång du startar Woggle går du inte in i kanalerna igen). Lägg till kanalinformationen i [inställningen channels för servern](sv-Servers#channels) i konfigurationsfilen.
[^10]: Om du inte är med i kanalen i bufferten kan argumentet `chanlist` utelämnas, då gäller kanalen i bufferten.
[^11]: Kommandot körs lokalt med `sh -c` på Unix-liknande system och `cmd /C` på Windows. Bara den första icke-tomma raden av stdout används. Börjar raden med `/` tolkas den som ett kommando, annars skickas den som ett vanligt meddelande. `/exec` är avstängt som standard och måste slås på uttryckligen i [`buffer.commands.exec`](sv-Buffer#exec).
[^12]: Kräver att servern annonserar `soju.im/filehost`, eller att [`filehost.override`](sv-Servers#filehost) är satt.
[^13]: Servervariabeln anger vilken server som ska frågas, och kan sättas till den nick som slås upp för att välja server automatiskt. T.ex. om du är på Libera Chat och vill köra WHOIS på `hunter2` försöker `/whois hunter2 hunter2` köra `/whois zinc.libera.chat hunter2`
