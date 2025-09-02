Hope, i didn't forget anything...

### Menu->Print:
Avaliable G-Code files are sorted by modification time. Newer - first.
You can select and press `PRINT` button.
If no printing is going - new print starts.
If there is printing, you will be moved to Status Screen. So, depend on file you selected, buttons `PAUSE` and `STOP` will be active (you selected same file as printing now, or not (if filename is different).

### Menu->Setup->Temp
Allows you to set target temperature for extruder and heatbed.
### Menu->Setup->Motor
Send M84 to the Printer to disable motors.
### Menu->Setup->Status
Sow you status screen. Everything, except, time is same as stock anycubic i3 mega. Time value can be configured by [time] section in the config file. By default - print_time will be shown. I use time-left-slicer. For me it is most accurate.
### Menu->Setup->Speed
Set fan speed: M106 S{VALUE}
Set print speed: M220 S{VALUE}
### Menu->Tools->Reset
Unfortunately there is no feedback to serial port. The only thing this button do - is pull down LCD RST pin to GND.
You can connect this pin by wire to your mainboard RST pin, but this is out of scope of moonraker-hmi.

### Menu->Tools->Home
Home axes. By one or all.
### Menu->Tools->Axis
Move Axis same as stock.
### Menu->Tools->Preheat
You can set desired preheat temperatures from configuration file
### Menu->Tools->Cooling
Disable heaters
### Menu->Tools->Filament
`Filament In` runs FILAMENT_LOAD macro.
`Filament Remove' runs FILAMENT_UNLOAD macro.
`Stop` Stock LCD send G1 E+10F700 each second. But for klipper it is nonsense. So, if you want to run FILAMENT_LOAD marco twice, you should press  `Filament In` `Stop` `Filament In` in a row.
Be sure you set this macroses in the klipper config.

## Other features
On print stop you will get stock print Done notification with print time.
If you turn on heater from WEB-UI, LCD will set status Nozzle heating. As soon as Extruder temp reach Target temp - Nozzle Heating Done will be sent. Same for heatbed.
Status `Print From SD Card` automatically set if printer state is `printitng`
