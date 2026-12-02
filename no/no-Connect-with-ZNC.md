# Koble til med ZNC

*Oversatt fra [engelsk](no-Connect-with-ZNC). Rediger gjerne på GitHub.*

> [!NOTE]
> Det anbefales å koble til med [soju](no-Connect-with-soju) fremfor ZNC, fordi soju har bedre støtte for IRCv3-funksjoner (og slår dem på som standard).

For å koble til en [**ZNC**](https://wiki.znc.in/ZNC)-bouncer kan oppsettet
under brukes som mal. Bare endre det så det passer med dine opplysninger.

```toml
[servers.libera]
nickname ="<nickname-on-network>"
server = "znc.example.com"
username = "<znc-user>/<znc-network>"
password = "<your-password>"
```


ZNC 1.10.0 og nyere tillater SASL PLAIN-autentisering hvis modulen [`saslplainauth`](https://wiki.znc.in/Saslplainauth) er lastet i ZNC.

```toml
[servers.libera.sasl.plain]
username = "<znc-user>/<znc-network>"
password = "<your-password>"
```


Avhengig av hvordan ZNC er satt opp, kan du trenge disse ekstra innstillingene:

Bruker ZNC et selvsignert eller utløpt sertifikat? Se:
[`servers.<name>.dangerously_accept_invalid_certs`](no-Servers#dangerously_accept_invalid_certs)

Lytter ZNC på en annen port? Se:
[`servers.<name>.port`](no-Servers#port)

Kobler du til med flere klienter? Se:
[multiple clients](https://wiki.znc.in/Multiple_clients)

## TLS-kompatibilitet

Eldre ZNC- eller OpenSSL-installasjoner tilbyr kanskje bare utdaterte
chifferpakker (cipher suites) som Woggles TLS-bibliotek ikke støtter. En server som tilbyr TLS 1.2
er ikke nødvendigvis kompatibel hvis klienten og serveren ikke har noen
chifferpakke felles. Se [TLS-kompatibilitet og feilsøking](no-TLS-Troubleshooting) for Woggles
TLS-standarder og kommandoer som kan brukes til å finne ut hvorfor en TLS-handshake feiler.

ZNC-administratorer kan sette hvilke chifferpakker og protokollversjoner som godtas
med de globale innstillingene `SSLCiphers` og `SSLProtocols`.
Se den offisielle [ZNC-konfigurasjonsdokumentasjonen](https://wiki.znc.in/Configuration)
for valgene den installerte ZNC-versjonen støtter. Den offisielle
[ZNC-dokumentasjonen om herding](https://wiki.znc.in/HardeningTest) har flere sikkerhetsanbefalinger
som er kompatible med Woggle.
