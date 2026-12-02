# Forbind med ZNC

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Connect-with-ZNC)

> [!NOTE]
> Det anbefales at forbinde med [soju](da-Connect-with-soju) frem for ZNC på grund af den bredere understøttelse af IRCv3-funktioner, som soju i øjeblikket giver (og slår til som standard).

For at forbinde til en [**ZNC**](https://wiki.znc.in/ZNC)-bouncer kan konfigurationen
nedenfor bruges som skabelon. Ret den blot til, så den passer til dine loginoplysninger.

```toml
[servers.libera]
nickname ="<nickname-on-network>"
server = "znc.example.com"
username = "<znc-user>/<znc-network>"
password = "<your-password>"
```


ZNC 1.10.0 og nyere tillader SASL PLAIN-godkendelse, hvis modulet [`saslplainauth`](https://wiki.znc.in/Saslplainauth) er indlæst i ZNC.

```toml
[servers.libera.sasl.plain]
username = "<znc-user>/<znc-network>"
password = "<your-password>"
```


Afhængigt af din ZNC-opsætning kan du have brug for disse ekstra indstillinger:

Bruger din ZNC et selvsigneret eller udløbet certifikat? Se:
[`servers.<name>.dangerously_accept_invalid_certs`](da-Servers#dangerously_accept_invalid_certs)

Lytter din ZNC på en anden port? Se:
[`servers.<name>.port`](da-Servers#port)

Forbinder du med flere klienter? Se:
[flere klienter](https://wiki.znc.in/Multiple_clients)

## TLS-kompatibilitet

Ældre ZNC- eller OpenSSL-installationer tilbyder muligvis kun forældede
cipher suites, som ikke understøttes af Woggles TLS-bibliotek. En server, der tilbyder TLS 1.2, er ikke
nødvendigvis kompatibel, hvis klienten og serveren ikke har nogen cipher suite
til fælles. Se [TLS-kompatibilitet og fejlsøgning](da-TLS-Troubleshooting) for Woggles
TLS-standarder og kommandoer, der kan bruges til at diagnosticere mislykkede TLS-handshakes.

ZNC-administratorer kan konfigurere de accepterede cipher suites og protokolversioner
med de globale konfigurationsindstillinger `SSLCiphers` og `SSLProtocols`.
Se den officielle [ZNC-konfigurationsdokumentation](https://wiki.znc.in/Configuration)
for de indstillinger, den installerede ZNC-version understøtter. Den officielle
[ZNC-hardening-dokumentation](https://wiki.znc.in/HardeningTest) giver yderligere sikkerhedsanbefalinger,
som er kompatible med Woggle.
