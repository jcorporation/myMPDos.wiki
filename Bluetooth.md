Using bluetooth speakers with myMPDos.

## Enabling bluetooth

If bluetooth is disabled, enable it.
```
mount -oremount,rw /boot
sed -i 's/dtoverlay=disable-bt/#dtoverlay=disable-bt/' /boot/usercfg.txt
mount -oremount,ro /boot
apk add bluez bluez-alsa
savereboot.sh
```

## Configure bluetooth
Follow the steps described in the [Alpine wiki](https://wiki.alpinelinux.org/wiki/Raspberry_Pi_3_-_Setting_Up_Bluetooth)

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