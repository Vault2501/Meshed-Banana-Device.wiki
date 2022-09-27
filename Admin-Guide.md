# Admin Guide
Instructions for common administrative tasks on the MeshedBanana.
Login as `root` to use them.

## Passwords
### Default
root:`meshedbanana`

### Change root Password
```
passwd
```

### Change user Password
```
passwd nomad
```

## Switch to Access Point mode
To switch MeshedBanana from WiFi Client to Access Point, run
```
wifi_mode.sh ap
```

## Change Access Point settings
### SSID
Edit value for `ssid` in `/etc/hostapd.conf`

### WPA passphrase
Edit value for `wpa_passphrase` in `/etc/hostapd.conf`

### Apply changes
`systemctl restart hostapd`

### Switch to WiFi Client Mode
To switch MeshedBanana from Accass Point to WiFi client, run
```
wifi_mode.sh ap
```
If you already had a WiFi connection configured, MeshedBanana will connect to it.

### Connect to Wifi Network
```
nmtui-connect
```

## Change LoRa Device
By default the internal ESP32 connected to `ttyS3` is configured as LoRa device.
You can change this to use other devices via USB:  

### USB RNode:
```
set_lora_device.sh ttyACM0
```

### USB ESP32:
```
set_lora_device.sh ttyUSB0
```

### Apply changes
```
systemctl restart rnsd
```

