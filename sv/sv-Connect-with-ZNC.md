# Ansluta med ZNC

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Connect-with-ZNC)

> [!NOTE]
> Vi rekommenderar att ansluta med [soju](sv-Connect-with-soju) i stället för ZNC, eftersom soju just nu har bättre stöd för IRCv3-funktioner (och slår på dem som standard).

För att ansluta med en [**ZNC**](https://wiki.znc.in/ZNC)-bouncer kan konfigurationen
nedan användas som mall. Ändra bara så att den passar dina inloggningsuppgifter.

```toml
[servers.libera]
nickname ="<nickname-on-network>"
server = "znc.example.com"
username = "<znc-user>/<znc-network>"
password = "<your-password>"
```


ZNC 1.10.0 och nyare tillåter SASL PLAIN-autentisering om modulen [`saslplainauth`](https://wiki.znc.in/Saslplainauth) är laddad i ZNC.

```toml
[servers.libera.sasl.plain]
username = "<znc-user>/<znc-network>"
password = "<your-password>"
```


Beroende på hur din ZNC är uppsatt kan du behöva de här extra inställningarna:

Använder din ZNC ett självsignerat eller utgånget certifikat? Se:
[`servers.<name>.dangerously_accept_invalid_certs`](sv-Servers#dangerously_accept_invalid_certs)

Lyssnar din ZNC på en annan port? Se:
[`servers.<name>.port`](sv-Servers#port)

Ansluter du med flera klienter? Se:
[multiple clients](https://wiki.znc.in/Multiple_clients)

## TLS-kompatibilitet

Äldre ZNC- eller OpenSSL-installationer kan bara erbjuda gamla chiffersviter
som Woggles TLS-bibliotek inte stöder. En server med TLS 1.2 är inte
nödvändigtvis kompatibel om klienten och servern inte har någon chifferssvit
gemensam. Se [TLS compatibility and troubleshooting](sv-TLS-Troubleshooting) för Woggles
TLS-standardvärden och kommandon som kan användas för att felsöka misslyckade TLS-handskakningar.

ZNC-administratörer kan ställa in vilka chiffersviter och protokollversioner
som accepteras med de globala inställningarna `SSLCiphers` och `SSLProtocols`.
Se den officiella [ZNC-dokumentationen om
konfiguration](https://wiki.znc.in/Configuration) för vilka alternativ den
installerade ZNC-versionen stöder. Den officiella [ZNC-dokumentationen om
härdning](https://wiki.znc.in/HardeningTest) ger fler säkerhetsrekommendationer
som är kompatibla med Woggle.
