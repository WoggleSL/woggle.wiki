# Unix-signaler

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Unix-Signals)

Woggle understøtter Unix-signaler, så du kan styre programmet uden at genstarte det.

## SIGUSR1

Når Woggle modtager et `SIGUSR1`, genindlæser programmet konfigurationsfilen.

### Eksempel

```bash
pkill -u "$USER" --signal=SIGUSR1 ^woggle$
```
