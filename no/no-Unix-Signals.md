# Unix-signaler

*Oversatt fra [engelsk](no-Unix-Signals). Rediger gjerne på GitHub.*

Woggle støtter Unix-signaler for å styre programmet uten å starte det på nytt.

## SIGUSR1

Når Woggle mottar en `SIGUSR1`, laster programmet konfigurasjonsfilen på nytt.

### Eksempel

```bash
pkill -u "$USER" --signal=SIGUSR1 ^woggle$
```
