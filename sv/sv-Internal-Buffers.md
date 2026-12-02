# Interna buffertar

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Internal-Buffers)

Interna buffertar är buffertar som Woggle hanterar själv i stället för en IRC-server.

Du kan öppna dem från användarmenyn eller kommandoraden. Du kan också
[lägga till dem i sidopanelen](sv-Sidebar#internal-buffers).

- **Kanalövervakning** visar meddelanden från alla kanaler du är med i på ett ställe.
  [Konfiguration](sv-Channel-Monitor)
- **Highlights** visar meddelanden som highlightade dig.
  [Konfiguration](sv-Highlights)
- **Loggar** visar Woggles loggmeddelanden.
  [Konfiguration](sv-Logs)
- **Filöverföringar** visar dina pågående och slutförda filöverföringar.
  [Konfiguration](sv-File-Transfer)
- **Kanalupptäckt** visar kanaler som finns på en server.
  [Konfiguration av klickåtgärd](sv-Actions#click_channel_discovery)
- **Konfigurationseditor** låter dig redigera Woggles konfiguration i Woggle.
- **Sök** söker i meddelanden över alla servrar, kanaler och queries.
  Se [Sök](#sök).

Du kan ändra hur interna buffertar öppnas med
[åtgärden `open_internal`](sv-Actions#open_internal).

## Sök

Öppna sökningen från kommandoraden, användarmenyn,
[kortkommandot `search`](sv-Keyboard), ett nicks snabbmeny
("Search messages") eller med `/search [text]`.

Sökningen matchar hela ord, och det sista ordet medan du skriver det, så `rel` hittar
"release". Resultaten visas med de nyaste först, och nya matchande meddelanden läggs till
överst medan resultaten är rullade till toppen. Klicka på kanalnamnet i ett
resultat för att hoppa till meddelandet.

- `"exact phrase"` matchar ord som står bredvid varandra.
- `from:nick` visar bara meddelanden från `nick`.
- `in:#channel` visar bara meddelanden i `#channel` (eller i en query med ett nick).

Bara meddelanden som användare har skickat genomsöks. Historik från före Woggle började lagra den i
SQLite blir sökbar när dess buffert har öppnats.
