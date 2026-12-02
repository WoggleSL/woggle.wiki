# Sök efter uppdatering vid start

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Check-for-Update-on-Launch)

Woggle ignorerar den här inställningen. Den kommer från Halloy, där den söker efter nya versioner i Halloys repo. Woggle har i stället ett eget uppdateringsfönster (i menyn) som söker bland [Woggles releaser](https://github.com/WoggleSL/woggle/releases).

Det kan vara bra om du hellre litar på en pakethanterare.

## `check_for_update_on_launch`

> [!WARNING]
> `check_for_update_on_launch` är en rotnyckel, så den måste stå före alla sektioner.

> [!NOTE]
> Om en [standardproxy](sv-Proxy) är konfigurerad används den för att söka efter uppdateringar.

```toml
# Type: boolean
# Values: true, false
# Default: true

check_for_update_on_launch = true
```
