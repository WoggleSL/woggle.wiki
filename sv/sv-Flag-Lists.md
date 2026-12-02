# Flagglistor

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Flag-Lists)

Ord- och fraslistor som Woggle använder för att flagga meddelanden i ScoutLink-chatten.

- Ett ord eller en fras med små bokstäver per rad. Rader som börjar med `#` är kommentarer.
- Filerna heter `<category>-<lang>.txt`. Kategorier: `swear`, `slur`, `sexual`, `dating`, `grooming`, `personal`. Språk: `no`, `da`, `sv`, `en`.
- Listorna hålls sorterade och utan dubbletter av en GitHub Action vid push till `main`.
- Woggle läser också `<config dir>/flags/<samma filnamn>` på din egen dator och lägger de posterna ovanpå de delade listorna.
- `allow.txt` innehåller oskyldiga ord som innehåller en listad delsträng (till exempel `scunthorpe`, `assist`, `grass`). Ord här flaggas aldrig. En `flags/allow.txt` i din egen konfigurationsmapp läggs till den inbyggda listan (från v1.2.0; äldre versioner ersatte den).
  En rad med flera ord är en tillåten fras: en flagga som ligger helt inuti den släpps, medan samma ord på andra ställen fortfarande flaggas. Alla listor gäller för alla meddelanden, och så här hålls ord som är oskyldiga på ett annat språk rena, till exempel `fan of` (engelska) eller `klockan sex` (svenska «klockan sex»).

Poster kan sluta med ` # betydelse`, en kort engelsk förklaring till moderatorerna.
Lägg till ` !N` sist i en post för att sätta allvarlighetsgrad (1 är standard för swear, 2 eller 3 för starkare ord; sexual/dating/personal har 2 som standard, slur/grooming 3).
common-<lang>.txt listar vanliga vardagsord per språk och lang-sample-<lang>.txt innehåller exempeltext. Båda används bara för att gissa språket i ett meddelande.

## Postsyntax

- `word` eller `a phrase`: hela ord, oberoende av versaler och gemener, längsta frasen först.
- `word*`: alla ord som börjar med `word`. `*word`: alla ord som slutar på `word`. Minst 3 tecken före/efter stjärnan, bara ett ord.
- `re:<regex>`: ett reguljärt uttryck (Rust `regex`-syntax) som körs på det normaliserade meddelandet med små bokstäver. Mönster på över 200 tecken, eller som är för komplexa för att kompileras, hoppas över med en varning i loggen. Själva mönstret görs inte om till små bokstäver, så skriv `\d`, inte `\D`, med omsorg. Exempel: `re:\bhow\s+old\s+(?:are|r)\s+(?:you|u)\b # how old are you`.
- Betydelse (` # ...`) och allvarlighetsgrad (` !N`) fungerar likadant för alla typer av poster.

## Normalisering

Före matchning prövas meddelandet också med de här knepen ogjorda, och markeringarna pekar fortfarande på originaltexten:

- utdragna bokstäver: `faaaaen` blir `faen` (kortas till 1 eller 2 bokstäver, så både `faen` och `hell` kan matcha)
- leetspeak inuti ord med bokstäver: `4`=a, `3`=e, `1`=i, `0`=o, `5` och `$`=s, `7`=t, `@`=a
- lika kyrilliska/grekiska bokstäver och helbreddsbokstäver blir vanlig ASCII, tecken utan bredd tas bort
- 3 eller fler enstaka bokstäver åtskilda av enkla skiljetecken (`f.a.e.n`, `f a e n`, `f-a-e-n`) slås ihop

Æ, ø, å, ä och ö behålls som de är.

## Språkdetektering

Flaggan för fel språk jämför teckentrigrammen i ett meddelande (minst 15 bokstäver) med profiler byggda från `lang-sample-<lang>.txt` (vanlig exempeltext) och `common-<lang>.txt`. Det bästa språket måste ligga tydligt före det bästa tillåtna språket i kanalen.
