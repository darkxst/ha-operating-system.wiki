# Current status

## Working and Tested
* Ethernet
* Wifi + Bluetooth
* USB (includes debug console on the OTG/power port)
* Updates via USB using `.raucb` files
* Zigbee on `/dev/ttyS4` (ZHA may require a Zigbee firmware update before it works, use `Silabs Flasher` addon)
* Indicator on `/dev/ttyS3` ([Manual control](https://forum.ewelink.cc/t/reflash-your-ihost-with-your-own-linux-distribution/17102/55) only for the moment)
* Loading [configuration](https://github.com/home-assistant/operating-system/blob/dev/Documentation/configuration.md) via USB thumb drive
* Network storage

## Not implemented yet
* Indicator updates on boot etc
* HA integration for indicator + buttons
* Sound
* OTA updates