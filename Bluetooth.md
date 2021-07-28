Using bluetooth speakers with myMPDos.

## Enabling bluetooth

This step is only needed for the internal bluetooth chip.

If bluetooth is disabled, enable it.
```
mount -oremount,rw /boot
sed -i 's/dtoverlay=disable-bt/#dtoverlay=disable-bt/' /boot/usercfg.txt
mount -oremount,ro /boot
savereboot.sh
```

## Install packages
```
apk add bluez bluez-alsa
```

## Configure internal bluetooth

The Bluetooth controller is not automatically discovered on the UART. Test attaching it and check that the controller is found 
```
btattach -B /dev/ttyAMA0 -P bcm -S 115200 -N &
/etc/init.d/bluetooth start
```
After that `bluetoothctl list` should list your bluetooth controller.

If the interface is discovered after the attach, you can make attaching persistent by uncommenting the line next to "rpi bluetooth" in `/etc/mdev.conf`.
```
sed -i 's/^#ttyAMA0/ttyAMA0/' /etc/mdev.conf
```

## Enable a2dp
After that the ad2dp profile must be enabled.
```
echo 'command_args="--profile=a2dp-source"' >> /etc/init.d/bluealsa
```

## Reboot
Enable the services at startup, save and reboot again.
```
rc-update add bluetooth
rc-update add bluealsa
savereboot.sh
```
## Connect the bluetooth speakers
1. Discover the speaker
```
bluetoothctl power on
bluetoothctl agent on
bluetoothctl default-agent
bluetoothctl scan on
```
2. The speaker should appear
3. Connect the speaker
```
bluetoothctl pair <address>
bluetoothctl trust <address>
bluetoothctl connect <address>
```
4. Save the bluetooth state
```
lbu include /var/lib/bluetooth
lbu commit
```

## Configure MPD

Add following to `/etc/mpd.custom.conf`

```
audio_output {
       type            "alsa"
       name            "BT-Speaker"
       device          "bluealsa:DEV=<address>,PROFILE=a2dp"
       mixer_type      "software"
       format          "44100:16:2"
}
```
Restart MPD: `service mpd restart`

***
Reference: https://wiki.alpinelinux.org/wiki/Raspberry_Pi_3_-_Setting_Up_Bluetooth