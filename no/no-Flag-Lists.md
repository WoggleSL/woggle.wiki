# Flaggelister

Denne siden er en oversettelse. Hjelp til å forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/no-Flag-Lists)

Ord- og frasebaserte lister som Woggle bruker for å flagge meldinger i ScoutLink-chat.

- Ett ord eller én frase med små bokstaver per linje. Linjer som starter med `#` er kommentarer.
- Filene heter `<category>-<lang>.txt`. Kategorier: `swear`, `slur`, `sexual`, `dating`, `grooming`, `personal`. Språk: `no`, `da`, `sv`, `en`.
- Listene holdes sortert og uten duplikater av en GitHub Action ved push til `main`.
- Woggle leser også `<config dir>/flags/<samme filnavn>` på din egen maskin og legger de oppføringene oppå de delte listene.
- `allow.txt` inneholder uskyldige ord som har en listet delstreng i seg (for eksempel `scunthorpe`, `assist`, `grass`). Ord her flagges aldri. En `flags/allow.txt` i din egen konfigurasjonsmappe legges til den innebygde listen (fra v1.2.0; eldre versjoner erstattet den).
  En linje med flere ord er en tillatt frase: et flagg som ligger helt inni den droppes, mens samme ord andre steder fortsatt flagges. Alle lister gjelder for alle meldinger, og slik holdes ord som er uskyldige på et annet språk rene, for eksempel `fan of` (engelsk) eller `klockan sex` (svensk «klokka seks»).

Oppføringer kan ende med ` # betydning`, en kort engelsk forklaring til moderatorene.
Legg til ` !N` på slutten av en oppføring for å sette alvorlighetsgrad (1 er standard for swear, 2 eller 3 for sterkere ord; sexual/dating/personal har 2 som standard, slur/grooming 3).
common-<lang>.txt lister vanlige hverdagsord per språk og lang-sample-<lang>.txt inneholder eksempeltekst. Begge brukes bare til å gjette språket i en melding.

## Syntaks for oppføringer

- `word` eller `a phrase`: hele ord, uavhengig av store og små bokstaver, lengste frase først.
- `word*`: alle ord som begynner med `word`. `*word`: alle ord som slutter på `word`. Minst 3 tegn før/etter stjernen, bare ett ord.
- `re:<regex>`: et regulært uttrykk (Rust `regex`-syntaks) som kjøres på den normaliserte meldingen med små bokstaver. Mønstre på over 200 tegn, eller som er for komplekse til å kompileres, hoppes over med en advarsel i loggen. Selve mønsteret gjøres ikke om til små bokstaver, så skriv `\d`, ikke `\D`, med omhu. Eksempel: `re:\bhow\s+old\s+(?:are|r)\s+(?:you|u)\b # how old are you`.
- Betydning (` # ...`) og alvorlighetsgrad (` !N`) fungerer likt for alle typer oppføringer.

## Normalisering

Før treff sjekkes meldingen også med disse triksene angret, og markeringene peker fortsatt på den opprinnelige teksten:

- strukkede bokstaver: `faaaaen` blir `faen` (kortet ned til 1 eller 2 bokstaver, så både `faen` og `hell` kan treffe)
- leetspeak inni ord med bokstaver: `4`=a, `3`=e, `1`=i, `0`=o, `5` og `$`=s, `7`=t, `@`=a
- kyrilliske/greske bokstaver som ligner og fullbredde-bokstaver blir vanlig ASCII, tegn med null bredde fjernes
- 3 eller flere enkeltbokstaver delt med enkle skilletegn (`f.a.e.n`, `f a e n`, `f-a-e-n`) slås sammen

Æ, ø, å, ä og ö beholdes som de er.

## Språkgjenkjenning

Flagget for feil språk sammenligner tegn-trigrammene i en melding (minst 15 bokstaver) med profiler bygget fra `lang-sample-<lang>.txt` (vanlig eksempeltekst) og `common-<lang>.txt`. Det beste språket må ligge tydelig foran det beste tillatte språket i kanalen.
