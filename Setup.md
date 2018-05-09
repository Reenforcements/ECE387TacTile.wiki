# Setup #

This page describes how to set up the necessary hardware and software to create your own TacTile.

## Raspberry Pi Setup ##

### Installing OpenCV ###

Installing OpenCV 3 on a Raspberry Pi is a lengthy process. This tutorial [here](https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/).

### WiringPi ###
WiringPi is a pin based GPIO library for the Raspberry Pi. This is what we used for the GPIO portions of our code. It 
handles the zoom buttons and LED illumination. Installation instructions can be found [here](http://wiringpi.com/download-and-install/).

### SMBus ###
SMBus(System Management Bus) is a communication bus that is typically used on computer mainboards and PCBs. It closely mimics I2C in the way it communicates and therefore is an easy way to implement I2C. 


At the command line use the following commands. (Requires root privilege!) 
>```css
>>sudo apt-get install i2c-tools
>>sudo apt-get update
>//Depending on which board revision you have what you type may differ.
>>sudo i2cdetect -y 0
>//or
>>sudo i2cdetect -y 1
>```  
The i2cdetect command returns all detected I2C devices on the bus. This can be used as a basic troubleshooting method to see if a device is at least detected by the Pi.

The speed of the I2C communication must also be slowed down for reliable communication. This can be done by editing the boot config with `sudo nano /boot/config.txt` and adding the line `dtparam=i2c1_baudrate=200000` to the file. If a line with `i2c1_baudrate` already exists, edit it to be `200000`. The Raspberry Pi must be rebooted for the changes to take effect.

## Hardware ##

#### "Pins"

Each pin in the tactile array is actually a length of 3D printing filament. The filament is 1.75mm PLA. Filament of this specification is widely available online. Any color may be used.

#### Servos

The servos used in the project [can be purchased here in packs of ten](https://www.amazon.com/gp/product/B072V529YD/ref=oh_aui_search_detailpage?ie=UTF8&psc=1). They're necessary to actuate the tactile array to create different pin heights.

#### Tubing

Each servo needs tubing for the filament to run from the servo to the array. This ensures the filament doesn't bow or bend along the way, making the pin heights more accurate. The tubing is low friction, encouraging smooth and low stress servo operation. This tubing can be purchased [here in packs of 10 feet.](https://www.amazon.com/gp/product/B073RF7777/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1) The project uses roughly 20 feet.

#### 3D Printing

Most of the white pieces of plastic that you see in the project are 3D printed. The .stl files for these parts are located in the "3D CAD" directory. With these .stl files, you can 3D print the parts necessary to create your own TacTile. The parts can be 3D printed using a personal 3D printer, a printer at a local makerspace, or the .stl files can be uploaded to various 3D printing service websites to be purchased.