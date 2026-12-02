# Reduser støy

*Oversatt fra [engelsk](no-Reduce-Noise). Rediger gjerne på GitHub.*

Det er ikke uvanlig at kanaler har mange servermeldinger for hver vanlige melding, slik at det blir lite signal i forhold til støy. Woggle har flere innstillinger som kan redusere antallet synlige servermeldinger i chatloggen. Denne guiden går gjennom noen av dem.

## Slå sammen servermeldinger

Å [slå sammen](no-Buffer#condense) servermeldinger er på som standard. Da er de fortsatt synlige, men tar mindre plass. Hvis en kanal er veldig aktiv, kan likevel listene med sammenslåtte meldinger bli lange. Innstillingen [`max`](no-Buffer#max) begrenser hvor mange sammenslåtte meldinger som vises i hver blokk:

```toml
[buffer.server_messages.condense]
max = 15
```

## Smarte filtre

Noen typer servermeldinger kan ikke slås sammen. Da kan [smarte filtre](no-Buffer#smart) brukes til å skjule meldinger for brukere som ikke har sendt noen melding nylig. For å skjule part-meldinger for alle brukere som ikke har sendt en melding de siste 15 minuttene før de forlot kanalen, kan du for eksempel bruke:

```toml
[buffer.server_messages.part]
smart = 900 # seconds = 15 minutes
```

I mange kanaler utgjør join, part, quit og nickbytter mye støy, og de er som regel ikke interessante hvis brukeren ikke har vært aktiv. For å bruke smarte filtre på de meldingene kan du bruke disse innstillingene:

```toml
[buffer.server_messages]
join.smart = 900
part.smart = 900
quit.smart = 900
change_nick.smart = 900
```

Automatiske borte-meldinger sendes ofte som svar på hver eneste melding som kommer inn. Et smart filter for borte-meldinger skjuler nye borte-meldinger hvis det allerede har kommet en innenfor det angitte tidsrommet. For å skjule borte-meldinger hvis det allerede har kommet en de siste 12 minuttene, kan du bruke denne innstillingen:

```toml
[buffer.server_messages.away]
smart = 720 # seconds = 12 minutes
```

Smarte filtre kan også brukes på [interne meldinger](no-Buffer#internal_messages). Disse innstillingene kan skjule gamle tilkoblings- og frakoblingsmeldinger som ikke lenger er aktuelle. For å skjule alle tilkoblings- eller frakoblingsmeldinger som er eldre enn fem minutter, bruker du disse innstillingene:

```toml
[buffer.internal_messages]
success.smart = 300 # seconds = 5 minutes
error.smart = 300 # seconds = 5 minutes
```

## Slå av

Noen servermeldinger er ikke interessante, og da kan de skjules ved å slå dem av. Når servermeldinger er slått av, skjules de, men de forkastes ikke, og de kan vises igjen når de slås på igjen. Meldinger om endret vert (host) er for eksempel ofte uinteressante og kan skjules slik:

```toml
[buffer.server_messages.change_host]
enabled = false
```

## Ignorer

Hvis du har med en bråkete bruker eller bot å gjøre, kan et [ignoreringsfilter](no-Servers#filters) brukes til å skjule meldingene deres. For å skjule meldinger fra `ChanServ` i kanalen `#woggle` kan du for eksempel bruke denne innstillingen:

```toml
[servers.libera.filters]
ignore = [ { user = "ChanServ", channel = "#woggle" } ]
```
