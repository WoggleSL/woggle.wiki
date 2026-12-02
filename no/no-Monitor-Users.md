# Overvåk brukere

*Oversatt fra [engelsk](no-Monitor-Users). Rediger gjerne på GitHub.*

Woggle støtter [monitor](https://ircv3.net/specs/extensions/monitor) hvis serveren har IRCv3-utvidelsen Monitor (en protokoll som varsler når klienter kommer på nett eller går av nett).

For å bruke funksjonen må du legge til brukerne du vil overvåke. Det kan gjøres på to måter:

* Du kan legge en liste med brukere rett i konfigurasjonsfilen. [Se innstillingen.](no-Servers#monitor)
* Du kan legge til brukere med `/monitor` direkte i Woggle (brukere som legges til på denne måten huskes ikke etter at programmet startes på nytt).

Eksempler med kommandoen `/monitor`:

```
/monitor + casperstorm # Add user to list being monitored
/monitor - casperstorm # Remove user from list being monitored
/monitor c # Clear the list of users being monitored
/monitor l # Get list of users being monitored
/monitor s # For each user in the list being monitored, get their current status
```

[Varsler](no-Notifications#typer) kan settes opp for når overvåkede brukere kommer på nett eller går av nett. For eksempel:

```toml
[notifications.monitored_online]
show_toast = true

[notifications.monitored_offline]
show_toast = true
```

viser et toast-varsel hver gang en overvåket bruker skifter mellom av nett og på nett.
