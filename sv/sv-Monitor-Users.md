# Bevaka användare

Den här sidan är en översättning. Hjälp till att förbättra den: [redigera på GitHub](https://github.com/WoggleSL/woggle/wiki/sv-Monitor-Users)

Woggle har stöd för [monitor](https://ircv3.net/specs/extensions/monitor) om servern har IRCv3-tillägget Monitor (ett protokoll som meddelar när klienter blir online/offline).

För att använda funktionen måste du lägga till de användare du vill bevaka. Det kan göras på två sätt:

* Du kan lägga till en lista med användare direkt i konfigurationsfilen. [Se konfigurationsalternativet.](sv-Servers#monitor)
* Du kan lägga till användare med `/monitor` direkt i Woggle (användare som läggs till så här kommer inte ihåg när programmet startas om).

Exempel med kommandot `/monitor`:

```
/monitor + casperstorm # Add user to list being monitored
/monitor - casperstorm # Remove user from list being monitored
/monitor c # Clear the list of users being monitored
/monitor l # Get list of users being monitored
/monitor s # For each user in the list being monitored, get their current status
```

[Notiser](sv-Notifications#typer) kan ställas in för när bevakade användare går online eller offline. Till exempel:

```toml
[notifications.monitored_online]
show_toast = true

[notifications.monitored_offline]
show_toast = true
```

visar en toast-notis varje gång en bevakad användare byter mellan offline och online.
