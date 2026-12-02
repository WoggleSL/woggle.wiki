# Se etter oppdatering ved oppstart

*Oversatt fra [engelsk](no-Check-for-Update-on-Launch). Rediger gjerne på GitHub.*

Woggle ignorerer denne innstillingen. Den kommer fra Halloy, der den sjekker Halloys repo for nye versjoner. Woggle har i stedet eget oppdateringsvindu (i menyen), som sjekker [Woggle-utgivelsene](https://github.com/WoggleSL/woggle/releases).

Dette kan være nyttig hvis du heller vil stole på en pakkebehandler.

## `check_for_update_on_launch`

> [!WARNING]
> `check_for_update_on_launch` er en rotnøkkel, så den må stå før alle seksjoner.

> [!NOTE]
> Hvis den er satt opp, brukes [standardproxyen](no-Proxy) til å sjekke etter oppdateringer.

```toml
# Type: boolean
# Values: true, false
# Default: true

check_for_update_on_launch = true
```
