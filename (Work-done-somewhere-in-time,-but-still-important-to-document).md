To access the Raspberry Pi from start without a monitor, we had to make sure the Raspberry could login automatically and be able to choose a WiFi network based on our preferences. To achieve the autologin we did:

`sudo nano /usr/share/lightdm/lightdm.conf.d/60-lightdm-gtk-greeter.conf`

`[SeatDefaults]`
`greeter-session=lightdm-gtk-greeter`
`autologin-user=*username*`

where username is the default username. It could also be done by going to system, administration, users and groups and changing password to not ask. To make our life easier, the user and the machine name are the same.

To set WiFi priorities, we did:

`nmcli connection modify <Network_name> connection.autoconnect-priority 10`

where Network_name is the network SSID. When setting multiple networks, just give them different priorities.


