# TLS-kompatibilitet og feilsøking

*Oversatt fra [engelsk](no-TLS-Troubleshooting). Rediger gjerne på GitHub.*

Woggle bruker kryptoleverandøren `ring` i [rustls](https://github.com/rustls/rustls)
for TLS-forbindelser. TLS 1.2 og TLS 1.3 er slått på, med protokollversjoner,
chifferpakker (cipher suites), nøkkelutvekslingsgrupper og algoritmer for
signaturverifisering fra rustls' sikre standarder. Den fullstendige
listen over standard chifferpakker finner du i [`rustls`-dokumentasjonen](https://docs.rs/rustls/latest/rustls/crypto/ring/static.DEFAULT_CIPHER_SUITES.html).

## Feilsøke en TLS-handshake

Feilen `received fatal alert: HandshakeFailure` betyr at en TLS-handshake
ikke kunne fullføres med serveren. For at handshaken skal lykkes, *må* serveren
støtte TLS 1.2 eller TLS 1.3, og den *må* ha en chifferpakke, signaturalgoritme
og nøkkelutvekslingsgruppe felles med Woggle.

> [!TIP]
> [`dangerously_accept_invalid_certs`](no-Servers#dangerously_accept_invalid_certs)
> slår bare av sertifikatvalideringen. Den slår ikke på protokollversjoner,
> chifferpakker, signaturalgoritmer eller nøkkelutvekslingsmetoder som ikke støttes.

### [OpenSSL](https://openssl-library.org/)

Du kan teste TLS 1.3-handshaken til en server med OpenSSL med denne kommandoen:

```sh
echo | openssl s_client -connect HOST:PORT -tls1_3 -brief
```

der `HOST` og `PORT` byttes ut med adressen og porten du bruker i
serveroppsettet i Woggle.

Eller test en TLS 1.2-handshake med:

```sh
echo | openssl s_client -connect HOST:PORT -tls1_2 -brief
```

> [!TIP]
> Hvis du kobler til en server der `HOST` er (eller kan være) et navn i stedet for en IP-adresse,
> kan det være nødvendig å legge til `-servername HOST` etter `HOST:PORT`. Dette
> valget setter TLS Server Name Indication, som forteller serveren hvilket vertsnavn
> klienten prøver å koble til.

### [Nmap](https://nmap.org/)

En vellykket OpenSSL-handshake viser bare den ene chifferpakken som ble
avtalt i den forbindelsen. Nmap er et alternativ som kan brukes til å liste opp
chifferpakkene en server godtar. Bruk kommandoen:

```sh
nmap -Pn --script ssl-enum-ciphers -p PORT HOST
```

Nmap prøver å liste opp alle chifferpakker serveren godtar ved å
starte SSLv3/TLS-forbindelser gang på gang.

## Forbindelser beskyttet av en annen transport

Woggle lar deg ikke sette opp hvilke chifferpakker som godtas. Men hvis
hele forbindelsen går gjennom en pålitelig kryptert transport, for eksempel et
nøye satt opp VPN, kan TLS slås av med `use_tls = false`
(IRC-forbindelsen sendes da som klartekst). Det anbefales å bruke TLS når det
er mulig, og bare slå det av hvis du forstår risikoene.
