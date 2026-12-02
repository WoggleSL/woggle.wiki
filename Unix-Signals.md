# Unix Signals

Woggle supports Unix signals to control the application without restarting it.

## SIGUSR1

When Woggle receives a `SIGUSR1` the application will reload the configuration file.

### Example

```bash
pkill -u "$USER" --signal=SIGUSR1 ^woggle$
```
