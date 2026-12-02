# Overvåg brugere

Denne side er en oversættelse. Hjælp med at forbedre den: [rediger på GitHub](https://github.com/WoggleSL/woggle/wiki/da-Monitor-Users)

Woggle understøtter [monitor](https://ircv3.net/specs/extensions/monitor), hvis serveren har IRCv3-udvidelsen Monitor (en protokol til at få besked, når klienter går online/offline).

For at bruge funktionen skal du tilføje de brugere, du vil overvåge. Det kan gøres på to måder:

* Du kan tilføje en liste af brugere direkte i konfigurationsfilen. [Se konfigurationsindstillingen.](da-Servers#monitor)
* Du kan tilføje brugere med `/monitor` direkte i Woggle (brugere, der tilføjes på den måde, huskes ikke på tværs af genstarter af programmet).

Eksempler med kommandoen `/monitor`:

```
/monitor + casperstorm # Add user to list being monitored
/monitor - casperstorm # Remove user from list being monitored
/monitor c # Clear the list of users being monitored
/monitor l # Get list of users being monitored
/monitor s # For each user in the list being monitored, get their current status
```

[Notifikationer](da-Notifications#typer) kan konfigureres til, når overvågede brugere går online eller offline.  For eksempel:

```toml
[notifications.monitored_online]
show_toast = true

[notifications.monitored_offline]
show_toast = true
```

viser en toast-notifikation, hver gang en overvåget bruger skifter mellem offline og online.
