Hardware
---
1. Stock Anycubic i3 Mega LCD
2. CH340E based USB-UART adapter. It could be almost all USB-UART you prefer, but case STL designed for this one.
![USB-UART.png](https://github.com/Ogurezzz/Moonraker-HMI/blob/master/Pictures/USB-UART.png?raw=true)
3. [Printed case](https://github.com/Ogurezzz/Moonraker-HMI/tree/master/STLs) and some screws

Assembly advice
---
Desolder connector to fit in the case:

![no_connector](https://github.com/Ogurezzz/Moonraker-HMI/blob/master/Pictures/no_connector.jpg?raw=true)

Wiring
- LCD <-> USB-UART
- 5V <-> 5V
- VSS <-> GND
- RX <-> TX
- TX <-> RX

![Wiring_photo](https://github.com/Ogurezzz/Moonraker-HMI/blob/master/Pictures/wiring2.jpg?raw=true)

Use hot glue to fix all in place
![hot_glue](https://github.com/Ogurezzz/Moonraker-HMI/blob/master/Pictures/hot_glue.jpg?raw=true)

Install
--
```
cd ~
git clone https://github.com/Ogurezzz/Moonraker-HMI.git
cd Moonraker-HMI
~/Moonraker-HMI/scripts/install.sh
```
Follow instructions on the screen to install single or multiple instances.
Script will install dependencies, compile binary and register as many daemons as you request. Usually you will need only one service for one moonraker instance. Obviously you need separate LCD for each moonraker-hmi service instance.


Update
---
```
cd ~/Moonraker-HMI
git pull
make
```
Restart service after update.

Config file example
---
```
[connection]
#Your printer's address:
hots: http://192.168.5.12:7125
#Serial port that appeared on the machine you connect LCD to:
serial: /dev/serial/by-id/usb-1a86_USB_Serial-if00-port0
```

Case
---
Great thanks to [DrPerryCoke](https://github.com/DrPerryCoke) for Case model.