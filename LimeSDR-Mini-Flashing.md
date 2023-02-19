# LibUSB permissions

2023-02-19:

To give LibUSB permissions follow (this)[https://stackoverflow.com/questions/22713834/libusb-cannot-open-usb-device-permission-isse-netbeans-ubuntu].

Use `lsusb` to find the vendor ID. The vendor ID is before the `:` in the output:

```
jjvanthof@jjvanthof-desktop:/media/jjvanthof/RAID1_Volume/git/LimeSDR-Mini_GW$ lsusb
Bus 002 Device 002: ID 8087:8001 Intel Corp. 
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 006 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 005 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 002: ID 8087:8009 Intel Corp. 
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 004 Device 002: ID 0403:601f Future Technology Devices International, Ltd LimeSDR Mini
Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 003 Device 004: ID 046d:0825 Logitech, Inc. Webcam C270
Bus 003 Device 009: ID 046d:c245 Logitech, Inc. G400 Optical Mouse
Bus 003 Device 008: ID 046d:c316 Logitech, Inc. HID-Compliant Keyboard
Bus 003 Device 007: ID 0424:2514 Microchip Technology, Inc. (formerly SMSC) USB 2.0 Hub
Bus 003 Device 010: ID 045e:070f Microsoft Corp. LifeChat LX-3000 Headset
Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

In this case its `0403`. I created the file `limesdrmini.rules` with the following contents:
```
SUBSYSTEM=="usb", ATTRS{idVendor}=="0403", MODE="0666"
SUBSYSTEM=="usb_device", ATTRS{idVendor}=="0403", MODE="0666"
```

