# Gem adgangskoder i systemets nøglering

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Storing-Passwords-in-the-System-Keyring)

Systemets nøglering holder adgangskoder ude af din konfigurationsfil.

Sæt en nøgleringsindstilling til `true`:

```toml
[servers.liberachat]
password_keyring = true
```

Hvis posten mangler, spørger Woggle efter adgangskoden. Woggle gemmer den derefter i
systemets nøglering.

Brug kun én kilde til hver adgangskode. Sæt for eksempel ikke både `password`
og `password_keyring`.

## Postnavne

Værdien `true` bruger et automatisk postnavn. Du kan bruge dit eget navn
i stedet:

```toml
[servers.liberachat]
password_keyring = "my-irc-password"
```

## Systemunderstøttelse

Woggle bruger disse systemlagre:

- macOS Keychain
- Windows Credential Manager
- Secret Service på Linux og FreeBSD

På Windows skelner postnavne ikke mellem store og små bogstaver.

For at erstatte en gemt adgangskode skal du fjerne den fra systemlageret. Woggle spørger
efter den igen, når konfigurationen indlæses.

### Adgang i Flatpak

> [!TIP]
> For at få adgang til nøgleringe, mens Woggle kører i Flatpak, skal du manuelt give din installation af
> Woggle adgang til systemets nøglering. Du kan gøre det ved at køre:
>
>
> ```bash
> flatpak override --user --talk-name=org.freedesktop.secrets io.github.WoggleSL.Woggle
> ```

Flere Flatpak-tips findes i denne [guide](da-Flatpak-Tips#adgang-til-nøglering).
