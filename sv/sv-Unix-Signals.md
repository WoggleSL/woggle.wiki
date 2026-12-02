# Unix-signaler

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Unix-Signals)

Woggle stöder Unix-signaler för att styra programmet utan att starta om det.

## SIGUSR1

När Woggle tar emot en `SIGUSR1` läser programmet in konfigurationsfilen igen.

### Exempel

```bash
pkill -u "$USER" --signal=SIGUSR1 ^woggle$
```
