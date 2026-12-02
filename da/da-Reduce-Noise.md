# Reducér støj

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Reduce-Noise)

Det er ikke ualmindeligt, at kanaler har mange serverbeskeder for hver almindelig besked, hvilket giver et dårligt signal-til-støj-forhold.  Woggle har forskellige indstillinger, der kan hjælpe med at reducere antallet af synlige serverbeskeder i chatloggen.  Denne guide gennemgår nogle af dem.

## Slå serverbeskeder sammen

[Sammenslåning](da-Buffer#condense) af serverbeskeder er aktiveret som standard og holder dem synlige, mens deres visuelle indvirkning reduceres.  Men hvis en kanal er meget aktiv, kan lister af sammenslåede beskeder stadig blive lange. Indstillingen [`max`](da-Buffer#max) begrænser, hvor mange sammenslåede beskeder der vises i hver blok:

```toml
[buffer.server_messages.condense]
max = 15
```

## Smarte filtre

Nogle typer serverbeskeder kan ikke slås sammen, og her kan [smarte filtre](da-Buffer#smart) bruges til at skjule beskeder for brugere, der ikke har sendt en besked for nylig.  For eksempel kan part-beskeder skjules for alle brugere, der ikke har sendt en besked inden for de 15 minutter, før de forlod kanalen:

```toml
[buffer.server_messages.part]
smart = 900 # seconds = 15 minutes
```

I mange kanaler udgør join, part, quit og nickskift en masse støj og er som regel ikke relevante, hvis brugeren ikke har været aktiv.  Disse indstillinger kan bruges til at smart-filtrere de beskeder:

```toml
[buffer.server_messages]
join.smart = 900
part.smart = 900
quit.smart = 900
change_nick.smart = 900
```

Automatiske away-beskeder sendes ofte som svar på hver modtaget besked.  Et smart filter for away-beskeder skjuler nye away-beskeder, hvis der er modtaget en away-besked inden for det angivne tidsrum.  Så for at skjule away-beskeder, hvis der allerede er modtaget én inden for de seneste 12 minutter, kan følgende indstilling bruges:

```toml
[buffer.server_messages.away]
smart = 720 # seconds = 12 minutes
```

Smarte filtre kan også bruges på [interne beskeder](da-Buffer#internal_messages).  Disse indstillinger kan bruges til at skjule gamle forbindelses- og afbrydelsesbeskeder, som ikke længere er relevante.  For eksempel kan du bruge disse indstillinger til at skjule alle forbindelses- eller afbrydelsesbeskeder, der er ældre end fem minutter:

```toml
[buffer.internal_messages]
success.smart = 300 # seconds = 5 minutes
error.smart = 300 # seconds = 5 minutes
```

## Deaktivér

Nogle serverbeskeder er måske ikke interessante, og så kan de skjules ved at deaktivere dem;  når serverbeskeder er deaktiveret, skjules de, men de kasseres ikke og kan vises igen, når de aktiveres igen.  For eksempel er serverbeskeder om værtsskift ofte uinteressante og kan skjules med:

```toml
[buffer.server_messages.change_host]
enabled = false
```

## Ignorér

Hvis du har med en larmende bruger eller bot at gøre, kan et [ignorér-filter](da-Servers#filters) bruges til at skjule deres beskeder.  For eksempel kan følgende indstilling bruges til at skjule beskeder fra `ChanServ` i kanalen `#woggle`:

```toml
[servers.libera.filters]
ignore = [ { user = "ChanServ", channel = "#woggle" } ]
```
