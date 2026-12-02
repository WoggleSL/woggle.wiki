# Lagre passord i systemets nøkkelring

*Oversatt fra [engelsk](no-Storing-Passwords-in-the-System-Keyring). Rediger gjerne på GitHub.*

Systemets nøkkelring holder passord ute av konfigurasjonsfilen.

Sett et nøkkelringvalg til `true`:

```toml
[servers.liberachat]
password_keyring = true
```

Hvis oppføringen mangler, ber Woggle om passordet. Woggle lagrer det deretter
i systemets nøkkelring.

Bruk bare én kilde per passord. Ikke sett for eksempel både `password`
og `password_keyring`.

## Oppføringsnavn

Verdien `true` bruker et automatisk oppføringsnavn. Du kan bruke ditt eget navn
i stedet:

```toml
[servers.liberachat]
password_keyring = "my-irc-password"
```

## Støtte på ulike systemer

Woggle bruker disse systemlagrene:

- macOS Keychain
- Windows Credential Manager
- Secret Service på Linux og FreeBSD

På Windows skiller ikke oppføringsnavn mellom store og små bokstaver.

For å bytte et lagret passord fjerner du det fra systemlageret. Woggle ber om
det på nytt når konfigurasjonen lastes inn.

### Tilgang i Flatpak

> [!TIP]
> For å bruke nøkkelringer når Woggle kjører i Flatpak, må du manuelt gi din installasjon av
> Woggle tilgang til systemets nøkkelring. Det gjør du ved å kjøre:
>
>
> ```bash
> flatpak override --user --talk-name=org.freedesktop.secrets io.github.WoggleSL.Woggle
> ```

For flere Flatpak-tips, se denne [guiden](no-Flatpak-Tips#tilgang-til-nøkkelring).
