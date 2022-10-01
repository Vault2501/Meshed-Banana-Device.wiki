# FAQ
**Q:** Why a Banana Pi Zero?<br>
**A:**<br>
Simply due to the sparsity of the Raspberry Pi Zero, the Banana Pi version was chosen as it has the same size and thus can be exchanged, giving you the option of a Meshed Raspberry. All build instructions given here can also be applied to a Raspberry Pi zero, only the Banana Pi Zero disk image will not work on a Raspberry Pi.

**Q:** Why Reticulum?<br>
**A:**<br>
Other than mesh networking projects like e.g. meshtastic, the reticulum stack is not restricted to a LoRa network, but can also be used over other rf based networks like cb radio as well as internet protocols like TCP/IP or I2P. This enables users to bridge LoRa networks into the internet and thus giving the ability to connect separated rf based networks or extend connectivity via rf.<br>

**Q:** What can I do with it?<br>
**A:**<br>
The principle of Meshed Banana is to connect to other LoRa nodes in range and to a local Wifi network. It then runs a reticulum mesh node which is accessible from Wifi and LoRa and forwards reticulum packages from one network to the other. This gives some possible use cases:<br>

- Run sensors in a LoRa network, and access the data via your WiFi network on e.g. a mobile phone that runs a reticulum enabled app
- Put a Meshed Banana in your and your neighbors home and enjoy your fully private encrypted mesh network
- Connect a cb radio via an TNC to two Meshed Bananas and connect two isolated sites over large distances<br>

**Q:** Why don't you just connect a ESP32 Lora device to your Laptop?<br>
**A:** That would be too easy ;)<br>
The main reason for this project was to create a an easy way to build a bunch of LoRa devices to play with the mesh functionality, which needs more than 2 devices at least.<br>