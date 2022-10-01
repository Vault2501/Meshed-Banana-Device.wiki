# User Guide
Instructions for users of the MeshedBanana

## Powering on
Connect a micro usb power cable to the usb port on top, close to the smll antenna.

## Login
MeshedBanana comes with a default user that has reticulum and tools installed.

**Username** `nomad`

**Password** `nomad` 

## Change Password
It is highly recommended to change to user password. Login as user and run
```
passwd
```

## Network Access
Meshed Banana can be run as client in an existing WiFi network and act as LoRa router for all devices in it, or as a Access Point that can be connected to from other devices via WiFi.

### Access Point
If MeshedBanana is in Access Point mode, it can be connected to from a computer or smartphone via WiFi.

**Default SSID** `MeshedBananaXXXXX`

**Default Passphrase** `012345678`

### Client
If MeshedBanana is configured as WiFi client, you can connect to an existing WiFi network with
```
sudo nmtui-connect
```

### Routing
By default, MeshedBanana acts as router between devices connected via WiFi and other MeshedBananas/Reticulum-LoRa nodes in Client and in Access Point mode. Simply turn it on.

### Applications
#### Nomadnet
[Nomadnet](https://github.com/markqvist/nomadnet) is a terminal based chat application that allows secure 1:1 chats over the reticulum network.<br>
**Status:** Preconfigured with LoRa interface<br>
![](https://github.com/Vault2501/Meshed-Banana-Device/wiki/pictures/applications/nomadnet.png)

You can run it directly on Meshed Banana by executing
```
nomadnet
```

#### Sideband
[Sideband](https://github.com/markqvist/Sideband) is an reticulum 1:1 chat application for Android that can be used with Meshed Banana via Wifi.<br>
**Status** Tested<br>
![](https://github.com/Vault2501/Meshed-Banana-Device/wiki/pictures/applications/sideband.png)