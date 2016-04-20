#Archim prototype v0.2a

### Specification
* CPU: atsam3x8e
* Drivers: drv8825 (5x)
* Mosfets: 4 high power and 2 low power.
* SPIFLASH: replacement for EEPROM. 
* USB Isolation: ADUM4160.


### Schematic
https://raw.githubusercontent.com/ultimachine/Archim/567d44b187b52719a4aaf4db5350c280a62d284d/ProjectOutputs/Archim_0.2a_No%20Variations_VarRevNo.PDF

### Software requirements
Arduino 1.6.0 with Ambit Addons (bundled with firmware)

### Firmware
Marlin4due fork: https://github.com/ultimachine/Marlin4Due

### Install Arduino Ambit Addons
Copy the 'ultimachine' folder bundled with Marlin4due into your Arduino 1.6.0 hardware folder. Check that the Ambit board shows up in 'Tools -> Board -> Ambit'

Marlin4Due/ArduinoAddons/Arduino_1.6.0/hardware/ultimachine

### Erase Firmware
Uploading new firmware requires an erase every time. Hold Erase and Press Reset.
It is possible to have Arduino perform an automatic erase in future addons.

### Windows verify bootloader:
The 'Bossa Program Port' (COM port) will show up in Device Manager on Windows. 

### Linux verify bootloader
Under linux you can verify the bootloader is running with 'lsusb' command showing the following info:

ID 03eb:6124 Atmel Corp. at91sam SAMBA bootloader

### USB Notes
The board requires custom ArduinoAddons for USB to function. The USB isolator we use only functions at Full Speed and the Arduino Due core only functions at High Speed. Currently we have ArduinoAddons for Arduino 1.6.0 distributed with a Marlin4due fork.

### Troubleshooting
Lost COM port after flashing: Flashing the board using the Arduino Due core will cause the USB to not function. To fix perform a manual erase.



