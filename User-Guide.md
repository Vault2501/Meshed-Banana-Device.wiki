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

### Nomadnet
You can also run the messaging application nomadnet on the MeshedBanana
```
nomadnet
```