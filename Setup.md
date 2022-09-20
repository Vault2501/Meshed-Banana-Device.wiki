# Copy image to SD Card
- [Build](https://github.com/Vault2501/Meshed-Banana-image/wiki/Build-Meshed-Banana-Image) or [download](https://drive.google.com/file/d/1DScvHtO_SD-lXaykb0QlwCe_j3PSC_U4/view?usp=sharing) the Meshed Banana Armbian OS image
- Extract the image
  ```
  unxz Armbian_22.11.0-trunk_Bananapim2zero_bullseye_current_5.15.68_minimal.img.xz
  ```
- Copy it to a micro SD card using dd or any other imager tool and boot it in the Meshed Banana.
  ```
  sudo dd if=Armbian_22.11.0-trunk_Bananapim2zero_bullseye_current_5.15.68_minimal.img of=<SD_CARD_DEVICE> bs=1024k status=progress 
  ```

# Display
To setup a Meshed Banana, you can either connect a hdmi monitor and a mouse/keyboard via an otg adapte and a usb hub, or use a serial<->usb adapter connected to the serial debug connection. Please connect this **before you first boot your MESHED Banana!**

## Using the serial port
- Plug a FTDI Serial<->USB adapter into the serial debug port of the Meshed Banana. Make sure the voltage is set to 3.3V!
- Connect the adapter to the usb port of a computer running linux
- Start a serial console program, like e.g. screen to interface with the Meshed Banana. Please set `<USB DEVICE>` accordingly, like e.g. `/dev/ttyUSB0`
```
screen <USB DEVICE> 115200
```

You should now just see a black screen. Now power up the the Meshed Banana by plugging a USB power supply into the Banana Pi zero. If everything is working, you now should see the Armbian boot messages. It will hang for some time at `starting kernel`, this is expected and might take up to 2 minutes on the first bootup.


# Initial Boot 
Upon the first boot, Armbian provides a setup process for configuring the root password, as well creating a user and connecting to wifi. After this setup is finished, logout and login as the newly created user. At this first login, the reticulum files are copied into the users home. After that, please logout and login again, to have the reticulum binaries in your PATH.

Here an example of the Armbian first boot(might take some seconds to load)
![](https://raw.githubusercontent.com/wiki/Vault2501/Meshed-Banana-image/images/bpi_zero_bootup_new.GIF)
