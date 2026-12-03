# Flaglister

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Flag-Lists)

Ord- og sætningslister, som Woggle bruger til at flagge beskeder i ScoutLink-chat.

- Ét ord eller én sætning med små bogstaver pr. linje. Linjer, der starter med `#`, er kommentarer.
- Filerne hedder `<category>-<lang>.txt`. Kategorier: `swear`, `slur`, `sexual`, `dating`, `grooming`, `personal`. Sprog: `no`, `da`, `sv`, `en`.
- Listerne holdes sorteret og uden dubletter af en GitHub Action ved push til `main`.
- Woggle læser også `<config dir>/flags/<samme filnavn>` på din egen maskine og lægger de indgange oven på de delte lister.
- `allow.txt` indeholder uskyldige ord, der indeholder en listet delstreng (for eksempel `scunthorpe`, `assist`, `grass`). Ord her bliver aldrig flaggede. En `flags/allow.txt` i din egen konfigurationsmappe lægges til den indbyggede liste (fra v2.0.0; ældre versioner erstattede den).
  En linje med flere ord er en tilladt sætning: et flag, der ligger helt inde i den, bliver droppet, mens samme ord andre steder stadig bliver flaggede. Alle lister gælder for alle beskeder, og sådan holdes ord, der er uskyldige på et andet sprog, rene, for eksempel `fan of` (engelsk) eller `klockan sex` (svensk «klokken seks»).

Indgange kan slutte med ` # betydning`, en kort engelsk forklaring til moderatorerne.
Tilføj ` !N` til sidst i en indgang for at sætte alvorlighed (1 er standard for swear, 2 eller 3 for stærkere ord; sexual/dating/personal har 2 som standard, slur/grooming 3).
common-<lang>.txt lister almindelige hverdagsord pr. sprog, og lang-sample-<lang>.txt indeholder eksempeltekst. Begge bruges kun til at gætte sproget i en besked.

## Syntaks for indgange

- `word` eller `a phrase`: hele ord, uafhængigt af store og små bogstaver, længste sætning først.
- `word*`: ethvert ord, der begynder med `word`. `*word`: ethvert ord, der slutter på `word`. Mindst 3 tegn før/efter stjernen, kun ét ord.
- `re:<regex>`: et regulært udtryk (Rust `regex`-syntaks), der køres på den normaliserede besked med små bogstaver. Mønstre på over 200 tegn eller for komplekse til at kompilere springes over med en advarsel i loggen. Selve mønsteret bliver ikke lavet om til små bogstaver, så skriv `\d`, ikke `\D`, med omhu. Eksempel: `re:\bhow\s+old\s+(?:are|r)\s+(?:you|u)\b # how old are you`.
- Betydning (` # ...`) og alvorlighed (` !N`) virker ens for alle typer indgange.

## Normalisering

Før matchning bliver beskeden også prøvet med disse tricks fortrudt, og markeringerne peger stadig på den oprindelige tekst:

- strakte bogstaver: `faaaaen` bliver til `faen` (kortet ned til 1 eller 2 bogstaver, så både `faen` og `hell` kan ramme)
- leetspeak inde i ord med bogstaver: `4`=a, `3`=e, `1`=i, `0`=o, `5` og `$`=s, `7`=t, `@`=a
- kyrilliske/græske bogstaver, der ligner, og fuldbredde-bogstaver bliver til almindeligt ASCII, tegn uden bredde fjernes
- 3 eller flere enkeltbogstaver adskilt af enkelte skilletegn (`f.a.e.n`, `f a e n`, `f-a-e-n`) bliver slået sammen

Æ, ø, å, ä og ö bevares, som de er.

## Sprogdetektion

Flaget for forkert sprog sammenligner tegn-trigrammerne i en besked (mindst 15 bogstaver) med profiler bygget ud fra `lang-sample-<lang>.txt` (almindelig eksempeltekst) og `common-<lang>.txt`. Det bedste sprog skal ligge tydeligt foran det bedste tilladte sprog i kanalen.
