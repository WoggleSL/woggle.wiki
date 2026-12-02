# Lagra lösenord i systemets nyckelring

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Storing-Passwords-in-the-System-Keyring)

Systemets nyckelring håller lösenord borta från din konfigurationsfil.

Sätt ett nyckelringsalternativ till `true`:

```toml
[servers.liberachat]
password_keyring = true
```

Om posten saknas frågar Woggle efter lösenordet. Därefter sparar Woggle det i
systemets nyckelring.

Använd bara en källa för varje lösenord. Sätt till exempel inte både `password`
och `password_keyring`.

## Postnamn

Värdet `true` använder ett automatiskt postnamn. Du kan använda ett eget namn
i stället:

```toml
[servers.liberachat]
password_keyring = "my-irc-password"
```

## Systemstöd

Woggle använder de här systemlagren:

- macOS Keychain
- Windows Credential Manager
- Secret Service på Linux och FreeBSD

I Windows skiljer postnamn inte på stora och små bokstäver.

För att ersätta ett sparat lösenord tar du bort det från systemlagret. Woggle
frågar efter det igen när konfigurationen läses in.

### Åtkomst i Flatpak

> [!TIP]
> För att komma åt nyckelringar när Woggle körs i Flatpak måste du själv ge din installation av
> Woggle åtkomst till systemets nyckelring. Det gör du genom att köra:
>
>
> ```bash
> flatpak override --user --talk-name=org.freedesktop.secrets io.github.WoggleSL.Woggle
> ```

Fler Flatpak-tips finns i den här [guiden](sv-Flatpak-Tips#åtkomst-till-nyckelringen).
