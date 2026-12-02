# TLS-kompatibilitet och felsökning

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-TLS-Troubleshooting)

Woggle använder kryptoleverantören `ring` i [rustls](https://github.com/rustls/rustls)
för TLS-anslutningar. TLS 1.2 och TLS 1.3 är aktiverade, med de
protokollversioner, chiffersviter, grupper för nyckelutbyte och algoritmer för signaturverifiering
som rustls säkra standardvärden ger. Den definitiva
listan över standardchiffersviterna finns i [`rustls`-dokumentationen](https://docs.rs/rustls/latest/rustls/crypto/ring/static.DEFAULT_CIPHER_SUITES.html).

## Felsöka en TLS-handskakning

Felet `received fatal alert: HandshakeFailure` betyder att en TLS-handskakning
inte kunde slutföras med servern. För att handskakningen ska lyckas
*måste* servern stödja TLS 1.2 eller TLS 1.3, och den *måste* ha en chifferssvit,
signaturalgoritm och grupp för nyckelutbyte gemensam med Woggle.

> [!TIP]
> [`dangerously_accept_invalid_certs`](sv-Servers#dangerously_accept_invalid_certs)
> stänger bara av certifikatvalideringen. Den aktiverar inte protokollversioner,
> chiffersviter, signaturalgoritmer eller metoder för nyckelutbyte som inte stöds.

### [OpenSSL](https://openssl-library.org/)

Du kan testa en servers TLS 1.3-handskakning med OpenSSL med kommandot:

```sh
echo | openssl s_client -connect HOST:PORT -tls1_3 -brief
```

där `HOST` och `PORT` ska ersättas med adressen och porten som används i
din serverkonfiguration för Woggle.

Eller testa en TLS 1.2-handskakning med:

```sh
echo | openssl s_client -connect HOST:PORT -tls1_2 -brief
```

> [!TIP]
> Om du ansluter till en server där `HOST` är (eller kan vara) ett namn i stället för en IP-adress
> kan det behövas att lägga till `-servername HOST` efter `HOST:PORT`. Det
> alternativet sätter TLS Server Name Indication, som talar om för servern vilket värdnamn
> klienten försöker ansluta till.

### [Nmap](https://nmap.org/)

En lyckad OpenSSL-handskakning visar bara den enda chifferssvit som förhandlades fram i
den anslutningen. Nmap är ett alternativ som kan användas för att lista de chiffersviter
som en server accepterar. Använd kommandot:

```sh
nmap -Pn --script ssl-enum-ciphers -p PORT HOST
```

Nmap försöker lista alla chiffersviter som servern accepterar genom att
gång på gång starta SSLv3/TLS-anslutningar.

## Anslutningar som skyddas av en annan transport

Woggle tillåter inte att de accepterade chiffersviterna ställs in. Men om
hela anslutningen går genom en betrodd krypterad transport, till exempel ett
noggrant konfigurerat VPN, kan TLS stängas av med `use_tls = false`
(IRC-anslutningen skickas då i klartext). Vi rekommenderar att du använder TLS när det
går, och bara stänger av det om du förstår riskerna.
