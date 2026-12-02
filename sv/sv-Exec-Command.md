# Kommandot exec

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Exec-Command)

Kommandot `/exec` kör ett lokalt skalkommando på din dator och skickar den första icke-tomma raden av stdout till den aktuella bufferten.

> [!WARNING]
> Slå bara på `/exec` om du litar på kommandona du tänker köra. Se [konfiguration av buffertkommandon](sv-Buffer#exec).

Exempel för Unix-liknande system:

```text
/exec printf '/me is on %s using %s' "$(hostname)" "$(uname -srm)"
```

Exempel med slumpat tärningskast:

```text
/exec printf '/me rolls %s (1-6)' "$((RANDOM % 6 + 1))"
```

Eftersom utdata skickas tillbaka in i inmatningen kan det vara bra att låta raden börja med `/me` eller ett annat IRC-kommando.

`/exec` fungerar också bra tillsammans med [alias](sv-Buffer#aliases). För kommandon du använder ofta kan ett alias spara dig från att skriva hela skalkommandot varje gång.
