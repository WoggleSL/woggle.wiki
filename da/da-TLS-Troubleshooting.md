# TLS-kompatibilitet og fejlsøgning

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-TLS-Troubleshooting)

Woggle bruger kryptoudbyderen `ring` fra [rustls](https://github.com/rustls/rustls)
til TLS-forbindelser. TLS 1.2 og TLS 1.3 er aktiveret, med de
protokolversioner, cipher suites, nøgleudvekslingsgrupper og signaturverifikations-
algoritmer, som rustls' sikre standarder giver. Den endelige
liste over standard-cipher suites findes i [`rustls`-
dokumentationen](https://docs.rs/rustls/latest/rustls/crypto/ring/static.DEFAULT_CIPHER_SUITES.html).

## Fejlsøgning af et TLS-handshake

Fejlen `received fatal alert: HandshakeFailure` angiver, at et TLS-handshake
ikke kunne gennemføres med serveren. For et vellykket handshake
*skal* serveren understøtte TLS 1.2 eller TLS 1.3, og den *skal* have en cipher suite, signatur-
algoritme og nøgleudvekslingsgruppe til fælles med Woggle.

> [!TIP]
> [`dangerously_accept_invalid_certs`](da-Servers#dangerously_accept_invalid_certs)
> slår kun certifikatvalidering fra. Den aktiverer ikke ikke-understøttede protokolversioner,
> cipher suites, signaturalgoritmer eller nøgleudvekslingsmetoder.

### [OpenSSL](https://openssl-library.org/)

Du kan teste en servers TLS 1.3-handshake med OpenSSL med kommandoen:

```sh
echo | openssl s_client -connect HOST:PORT -tls1_3 -brief
```

hvor `HOST` og `PORT` skal erstattes med den adresse og port, der bruges i
din Woggle-serverkonfiguration.

Eller test et TLS 1.2-handshake med:

```sh
echo | openssl s_client -connect HOST:PORT -tls1_2 -brief
```

> [!TIP]
> Hvis du forbinder til en server, hvor `HOST` er (eller kan være) et navn i stedet for en IP-
> adresse, kan det være nødvendigt at tilføje `-servername HOST` efter `HOST:PORT`. Denne
> indstilling sætter TLS Server Name Indication, som fortæller serveren, hvilket værtsnavn
> klienten forsøger at forbinde til.

### [Nmap](https://nmap.org/)

Et vellykket OpenSSL-handshake viser kun den ene cipher suite, der blev forhandlet af
den forbindelse. Nmap er et alternativ, der kan bruges til at opregne de cipher
suites, en server accepterer.  Med kommandoen:

```sh
nmap -Pn --script ssl-enum-ciphers -p PORT HOST
```

vil Nmap forsøge at opregne alle de cipher suites, serveren accepterer, ved
gentagne gange at starte SSLv3/TLS-forbindelser.

## Forbindelser beskyttet af en anden transport

Woggle tillader ikke, at de accepterede cipher suites konfigureres. Men hvis
hele forbindelsen føres gennem en betroet krypteret transport, såsom
et omhyggeligt konfigureret VPN, kan TLS slås fra med `use_tls = false`
(så IRC-forbindelsen sendes som klartekst). Det anbefales at bruge TLS, når det
er muligt, og kun slå det fra, hvis du forstår de tilhørende risici.
