# Exec-kommando

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Exec-Command)

Kommandoen `/exec` kører en lokal shell-kommando på din maskine og sender den første ikke-tomme linje af stdout til den aktuelle buffer.

> [!WARNING]
> Aktivér kun `/exec`, hvis du stoler på de kommandoer, du har tænkt dig at køre. Se [konfiguration af bufferkommandoer](da-Buffer#exec).

Eksempler til Unix-lignende systemer:

```text
/exec printf '/me is on %s using %s' "$(hostname)" "$(uname -srm)"
```

Eksempel på tilfældigt terningkast:

```text
/exec printf '/me rolls %s (1-6)' "$((RANDOM % 6 + 1))"
```

Da outputtet sendes tilbage i inputbufferen, kan det være nyttigt at starte linjen med `/me` eller en anden IRC-kommando.

`/exec` fungerer også godt sammen med [aliasser](da-Buffer#aliases). Til kommandoer, du bruger ofte, kan et alias spare dig for at skrive hele shell-kommandoen igen hver gang.
