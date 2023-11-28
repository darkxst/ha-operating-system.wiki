# Current status

## Working and Tested
* Ethernet
* Wifi + Bluetooth
* USB (includes debug console on the OTG/power port)
* Updates via USB using `.raucb` files
* Zigbee on `/dev/ttyS4` (ZHA may require a Zigbee firmware update before it works, use `Silabs Flasher` addon)
* Indicator on `/dev/ttyS3` - Install the [iHost Indicator](https://github.com/darkxst/ihost_indicator) integration, allows the use of buttons and the RGB indicator.
* Loading [configuration](https://github.com/home-assistant/operating-system/blob/dev/Documentation/configuration.md) via USB thumb drive
* Network storage

## Not implemented yet
* Indicator updates on boot etc
* Sound
* OTA updates