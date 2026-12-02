# Minska bruset

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Reduce-Noise)

Det är vanligt att kanaler har många servermeddelanden för varje vanligt meddelande, vilket ger dålig signal i förhållande till brus. Woggle har flera inställningar som kan minska antalet synliga servermeddelanden i chattloggen. Den här guiden går igenom några av dem.

## Komprimera servermeddelanden

[Komprimering](sv-Buffer#condense) av servermeddelanden är på som standard och håller dem synliga samtidigt som de tar mindre plats. Men är en kanal väldigt aktiv kan listorna med komprimerade meddelanden ändå bli långa. Inställningen [`max`](sv-Buffer#max) begränsar hur många komprimerade meddelanden som visas i varje block:

```toml
[buffer.server_messages.condense]
max = 15
```

## Smarta filter

Vissa typer av servermeddelanden kan inte komprimeras, och då kan [smarta filter](sv-Buffer#smart) användas för att dölja meddelanden om användare som inte har skrivit något på sistone. Så här döljer du till exempel part-meddelanden för alla användare som inte har skickat något meddelande under de 15 minuterna före att de lämnade:

```toml
[buffer.server_messages.part]
smart = 900 # seconds = 15 minutes
```

I många kanaler är join, part, quit och nickbyten mycket brus och oftast ointressanta om användaren inte har varit aktiv. Med de här inställningarna smartfiltrerar du de meddelandena:

```toml
[buffer.server_messages]
join.smart = 900
part.smart = 900
quit.smart = 900
change_nick.smart = 900
```

Automatiska frånvaromeddelanden skickas ofta som svar på varje meddelande som tas emot. Ett smart filter för frånvaromeddelanden döljer nya frånvaromeddelanden om ett har tagits emot inom den angivna tiden. Så för att dölja frånvaromeddelanden om ett redan har tagits emot de senaste 12 minuterna kan du använda följande inställning:

```toml
[buffer.server_messages.away]
smart = 720 # seconds = 12 minutes
```

Smarta filter kan också användas på [interna meddelanden](sv-Buffer#internal_messages). Med de här inställningarna kan du dölja gamla meddelanden om anslutning och frånkoppling som inte längre är aktuella. Så här döljer du till exempel alla anslutnings- och frånkopplingsmeddelanden som är äldre än fem minuter:

```toml
[buffer.internal_messages]
success.smart = 300 # seconds = 5 minutes
error.smart = 300 # seconds = 5 minutes
```

## Stäng av

Vissa servermeddelanden kan vara ointressanta, och då kan de döljas genom att stängas av. När servermeddelanden är avstängda döljs de, men de kastas inte bort och kan visas igen när de slås på igen. Meddelanden om ändrad värd är till exempel ofta ointressanta och kan döljas med:

```toml
[buffer.server_messages.change_host]
enabled = false
```

## Ignorera

Om du har problem med en störande användare eller bot kan ett [ignoreringsfilter](sv-Servers#filters) användas för att dölja deras meddelanden. Så här döljer du till exempel meddelanden från `ChanServ` i kanalen `#woggle`:

```toml
[servers.libera.filters]
ignore = [ { user = "ChanServ", channel = "#woggle" } ]
```
