myMPDos can be configured to shutdown the Raspberry Pi safely with a press of a button.

## Configuration

- Connect a button to pin 5 (GPIO 3 SCL) and pin 6 (Ground)
- Add the package mygpiod: `apk add mygpiod`
- Uncomment the line with gpio 3 in `/etc/mygpiod.conf`
- Enable and start the mygpiod service: `rc-update add mygpiod`, `service mygpiod start`

## How it works

### Power on

The WAKE_ON_GPIO powers on the the Raspberry Pi if you shortend pin 5 (GPIO 3 SCL) to ground. 

Reference: https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2711_bootloader_config.md

### Power off

The myGPIOd daemon listens on pin 5 (GPIO 3 SCL) and calls `/usr/bin/poweroff`.
