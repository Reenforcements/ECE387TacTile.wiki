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

Servos and 3D printing stuff