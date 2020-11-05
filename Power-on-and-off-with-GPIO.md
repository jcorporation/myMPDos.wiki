myMPDos can be configured to shutdown the raspberry savely with a press of a button. Since myMPDos 0.3.0 this feature can be enabled with the bootstrap option `SHUTDOWN_ENABLE`.

## Manual configuration

- Connect a button to pin 5 (GPIO 3 SCL) and pin 6 (Ground)
- Enable the gpio-shutdown overlay: add `dtoverlay=gpio-shutdown,gpio_pin=3,active_low=1,gpio_pull=up` to /boot/usercfg.txt
- Add the package evtest: `apk add evtest`
- Enable and start the gpio-shutdownd service: `rc-update add gpio-shutdownd`, `service gpio-shutdownd start`

## How it works

### Power on

The WAKE_ON_GPIO powers on the the rasperry if you shortend pin 5 (GPIO 3 SCL) to ground. 

Reference: https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2711_bootloader_config.md

### Power off
The gpio-shutdownd service listens on the event (`code 116 (KEY_POWER), value 1`) that the gpio-shutdown overlay creates and executes the `/usr/bin/saveshutdown.sh` script.
