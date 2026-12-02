# Søg efter opdatering ved start

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Check-for-Update-on-Launch)

Woggle ignorerer denne indstilling. Den stammer fra Halloy, hvor den søger efter nye versioner i Halloys repositorium. Woggle har i stedet sit eget opdateringsvindue (i menuen), som søger i [Woggle-udgivelserne](https://github.com/WoggleSL/woggle/releases).

Det kan være nyttigt, hvis du hellere vil stole på en pakkehåndtering.

## `check_for_update_on_launch`

> [!WARNING]
> `check_for_update_on_launch` er en rodnøgle, så den skal stå før alle sektioner.

> [!NOTE]
> Hvis den er konfigureret, bruges [standardproxyen](da-Proxy) til at søge efter opdateringer.

```toml
# Type: boolean
# Values: true, false
# Default: true

check_for_update_on_launch = true
```
