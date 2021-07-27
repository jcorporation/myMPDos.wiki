Using bluetooth speakers with myMPDos.

1. If bluetooth is disabled, enable it:
```
mount -oremount,rw /boot
sed -i 's/dtoverlay=disable-bt/#dtoverlay=disable-bt/' /boot/usercfg.txt
mount -oremount,ro /boot
apk add bluez bluez-alsa
savereboot.sh
```

2. Follow the steps described in the [Alpine wiki](https://wiki.alpinelinux.org/wiki/Raspberry_Pi_3_-_Setting_Up_Bluetooth)
3. Discover the speaker
```
bluetoothctl power on
bluetoothctl agent on
bluetoothctl default-agent
bluetoothctl scan on
```
4. The speaker should appear
5. Connect the speaker
```
bluetoothctl pair <address>
bluetoothctl trust <address>
bluetoothctl connect <address>
```
