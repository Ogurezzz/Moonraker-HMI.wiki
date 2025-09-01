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

Config file format
---
This description is same as [Klipper configuration reference](https://www.klipper3d.org/Config_Reference.html). So that it is possible to cut-and-paste it into a Moonraker-HMI config file.
```
# The connection section is must set parameters for communication between
# LCD and moonraker
[connection]
host:
#	Your printers IP address
serial:
#	Path to LCD UART device

# The preheat section allows you to set custom temperatures for Menu->Tools->Preheat buttons
[preheat]
#pla_hotend: 220
#	Extruder temperature to be set on Preheat PLA LCD button press
#pla_heatbed: 60
#	Heatbed temperature to be set on Preheat PLA LCD button press
#abs_hotend: 240
#	Extruder temperature to be set on Preheat ABS LCD button press
#abs_heatbed:100

[time]
#time_stat: print-time
#	print-time - total print time without heating time.
#	print-time-full - total print time with heating time included.
#	time-left-slicer - time, calculated by slicer program.
#	time-left-file - time, depends on gcode-file size.
#	time-left-avg - Average between time-left-slicer and time-left-file.
#	time-eta - Estimate Time Arrival.
```

Case
---
Great thanks to [DrPerryCoke](https://github.com/DrPerryCoke) for Case model.