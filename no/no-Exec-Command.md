# Exec-kommando

*Oversatt fra [engelsk](no-Exec-Command). Rediger gjerne på GitHub.*

Kommandoen `/exec` kjører en lokal skallkommando på maskinen din og sender den første linjen som ikke er tom fra stdout til den aktive bufferen.

> [!WARNING]
> Slå på `/exec` bare hvis du stoler på kommandoene du tenker å kjøre. Se [oppsett av bufferkommandoer](no-Buffer#exec).

Eksempler for Unix-lignende systemer:

```text
/exec printf '/me is on %s using %s' "$(hostname)" "$(uname -srm)"
```

Eksempel med tilfeldig terningkast:

```text
/exec printf '/me rolls %s (1-6)' "$((RANDOM % 6 + 1))"
```

Siden utdataene sendes tilbake til inndatafeltet, kan det være nyttig å starte linjen med `/me` eller en annen IRC-kommando.

`/exec` fungerer også godt sammen med [aliaser](no-Buffer#aliases). For kommandoer du bruker ofte, kan et alias spare deg for å skrive hele skallkommandoen på nytt hver gang.
