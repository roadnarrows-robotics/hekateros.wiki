Console access provides a low-level interface to your Hekateros Arm. This connection mode is useful when configuring the Ethernet and WiFi connections, or when troubleshooting difficult software issues. Console access is provided using serial communication over USB. To initiate a console connection, connect the USB Console port on the Hekateros Equipment deck to a USB port on your Host Computer.

![USB Console](https://github.com/roadnarrows-robotics/hekateros/wiki/images/HekaterosUSBConsoleAccess.png)

Once the USB connection has been made, a USB device will be available on your Host Computer (for example /dev/ttyUSB0). Use a terminal emulator program to open the console connection with serial configuration settings set to 115200/8-N-1, with no hw/sw flow control. We recommend using picocom:
```bash
user@host:~$ picocom -b115200 /dev/ttyUSB0
```
A successful console connection will result in the Hekateros root command prompt - this provides full access to the embedded COM inside the Hekateros arm.
```bash
root@hekateros:~#
```
To terminate the picocom session use the control sequence: **ctrl-A + ctrl-X**.
