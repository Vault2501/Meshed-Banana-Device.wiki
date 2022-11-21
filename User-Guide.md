# Powering on
Connect a micro usb power cable to the usb port on top, close to the small antenna.

# Credentials

## Local User
**Username** `nomad`<br>
**Password** `nomad` 

## Accesspoint
**SSID** `Meshed-Banana-XXXX`<br>
**Password** `ChangeMe`

## Accesspoint Web UI
**Username** `admin`<br>
**Password** `secret`

# Access
## Connect to Meshed Banana WiFi
After turning on, please wait for approx 5min on the first boot for the system to configure. After that, let your Phone/Laptop search for WiFi networks and connect to the one called `Meshed-Banana-XXXX` (XXXX being a random number). The Password is `ChangeMe`.<br>
![](pictures/usage/MeshedBanana_WiFi.png)

## Web UI
Once connected, you can open a browser window and go to `192.168.50.1`.<br>
Login with username`admin` and password `secret`.

## ssh
You can login to the system with `ssh nomad@192.168.50.1` with password `nomad`.

## vnc
You can connect to a Desktop running on the system at `vnc://192.168.50.1:5900` and then login there using the nomad user account.

# Security
As all accounts on the system are precreated and have default passwords, it is highly recommended to change your passwords on first power up

## Local User
- login via ssh (see above)
- change password
  `passwd nomad`

## Accesspoint
The password as well as the ssid for the accesspoint can be changed in the WebUI under `Accesspoint`

## WebUI
The password for the `admin` account of the WebUI can be changed in the WebUI under `Authentication`

# Connect to existing WiFi
If you have an existing Wifi network in reach, you can connect MeshedBanana to it using the Web UI:
- Login to `192.168.50.1`
- Click on `WiFi Client`
- If your local WiFi networks are not shown, click `rescan`
- Enter your WiFi Password for the network you want connect to and click `Add`
- Click on `Networking` to see the network address assigned to the system from the WiFi network.

You can now also access MeshedBanana from your local WiFi network via the assigned IP address

# Reticulum
Once started, MeshedBanana acts as reticulum propagation node and runs a nomadnet instance. You can simply use it to connect other reticulum applications, like e.g. Sideband on an Android device or Windows/Linux Desktop.
- Install latest Sideband version on e.g. an Android device and start it
- Connect it to the `Meshed-Banana-XXXX` access point or have it in the same WiFi network you connected MeshedBanana to
- Watch the announcement list of the Sideband app for a propagation node called `Meshed-Banana-XXXX` appear
- Select it as propagation node

In case you do not see the announcements, run nomadnet on MeshedBanana and manually trigger the announcement from there. Se below on how to run it on the system.

# LoRa
LoRa connectivity works automatically as soon as other Reticulum/LoRa devices are in reach.
In case you have to change the LoRa configuration for reticulum, you can run a small tool
- Login via ssh
  `ssh nomad@192.168.50.1`
- run it
  `lora_config.sh`

# Local Applications
## Nomadnet
[Nomadnet](https://github.com/markqvist/nomadnet) is a terminal based chat application that allows secure 1:1 chats over the reticulum network.<br>
![](https://github.com/Vault2501/Meshed-Banana-Device/wiki/pictures/applications/nomadnet.png)
You can run it directly on Meshed Banana.

### Via ssh/console
- Login via ssh
  `ssh nomad@192.168.50.1`
- Start it
  `nomadnet`

### Via vnc
- Connect via vnc
  `vncclient 192.168.50.1:5900`
- Login at the desktop
- Doublclick the `NomadNet` Icon

## Sideband
**PLEASE NOTE - SIDEBAND CURRENTLY IS NOT WORKING ON THE BANANA PI ZERO - UNDER INVESTIGATION**
[Sideband](https://github.com/markqvist/Sideband) is an reticulum 1:1 chat application for Android that can be used with Meshed Banana via Wifi.<br>
![](https://github.com/Vault2501/Meshed-Banana-Device/wiki/pictures/applications/sideband.png)

### Via vnc
- Connect via vnc
  `vncclient 192.168.50.1:5900`
- Login at the desktop
- Doublclick the `Sideband` Icon