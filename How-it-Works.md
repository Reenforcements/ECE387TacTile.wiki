# Overview

The TacTile allows the visually impaired to "see" non-braille documents using a number of technologies. Image capture and processing is performed by a Raspberry Pi running OpenCV 3. The Raspberry Pi sends the processed data to the Arduino using the I2C protocol. The Arduino controls the 25 servo motors through two I2C PWM servo driver boards to create the tactile array.

# Image Processing

The Raspberry Pi uses a library called Open Computer Vision, or OpenCV, to accomplish image capture and processing.

![The OpenCV Logo](https://github.com/Reenforcements/ECE387TacTile/blob/master/Images/OpenCVLogo.png?raw=true)


# Communication

# Servo Control