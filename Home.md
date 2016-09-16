#Archim prototype v0.2a
![](https://raw.githubusercontent.com/ultimachine/Archim/f3092cc149fcad3d60e6064343e2a3c0e30871ce/ProjectOutputs/Photos/archim0.2a.jpg)

### Specification
* CPU: atsam3x8e
* Drivers: drv8825 (5x)
* Mosfets: 4 high power and 2 low power.
* SPIFLASH: replacement for EEPROM. 
* USB Isolation: ADUM4160.

### Status
* Development Status: Under Development
* Availability: Not Released

### Considerations when upgrading from Rambo.
* Stepper Drivers run at 32 microstepping instead of 16 microstepping.
* On board microSD card reader.
* Not backwards compatible with old Marlin firmwares.
* No persistent COM port when powered off (uses native usb). Can crash host software if you fail to disconnect first.
* CPU runs at 3.3V. Peripherals need to be compatible with 3.3V logic levels.

### Schematic
https://raw.githubusercontent.com/ultimachine/Archim/567d44b187b52719a4aaf4db5350c280a62d284d/ProjectOutputs/Archim_0.2a_No%20Variations_VarRevNo.PDF

### Software requirements
Arduino 1.6.0 with Ambit Addons (bundled with firmware)

### Firmware
Marlin4due fork: https://github.com/ultimachine/Marlin4Due

Recommended Branch: https://github.com/ultimachine/Marlin4Due/tree/Ambit_SPIFLASH-merged
* fixes auto bed leveling (ignoring z offset)
* fixes RepRapDiscount GLCD.
* experimentally working SPIFLASH as configuration storage.

### Configuring Firmware (Archim Specific)
* Microstep Mode
Configuration_adv.h:

`#define MICROSTEP_MODES {32,32,32,32,32} // [1,2,4,8,16,32]`
* Stepper Motor Current
pins_AMBIT.h:

`#define DEFAULT_PWM_MOTOR_CURRENT  {1000, 1000, 1000, 1000, 1000} //X Y Z E0 E1, 1000 = 1000mAh`

### Experimental Addons
Allows upload without manual erase. Fixes usb speed warning. **Minimally Tested**

https://github.com/ultimachine/Marlin4Due/tree/ambit-addons160

* fixes usb speed warnings.
* fixes automatic bootloader mode on upload.

### Install Arduino Ambit Addons
Copy the 'ultimachine' folder bundled with Marlin4due into your Arduino 1.6.0 hardware folder. Check that the Ambit board shows up in 'Tools -> Board -> Ambit'

Marlin4Due/ArduinoAddons/Arduino_1.6.0/hardware/ultimachine

### Erase Firmware
Hold the erase button and press the reset button. 

### Windows verify bootloader:
The 'Bossa Program Port' (COM port) will show up in Device Manager on Windows. 

### Linux verify bootloader mode
Under linux you can verify the bootloader is running with 'lsusb' command showing the following info:

ID 03eb:6124 Atmel Corp. at91sam SAMBA bootloader

### USB Notes
The board requires custom ArduinoAddons for USB to function. The USB isolator we use only functions at Full Speed and the Arduino Due core only functions at High Speed. Currently we have ArduinoAddons for Arduino 1.6.0 distributed with a Marlin4due fork.

### Troubleshooting
Lost COM port after flashing: Flashing the board using the Arduino Due core will cause the USB to not function. To fix perform a manual erase.



