# Overview

The TacTile allows the visually impaired to "see" non-braille documents using a number of technologies. Image capture and processing is performed by a Raspberry Pi running OpenCV 3. The Raspberry Pi sends the processed data to the Arduino using the I2C protocol. The Arduino controls the 25 servo motors through two I2C PWM servo driver boards to create the tactile array.

# Image Capture and Processing

The Raspberry Pi uses a library called Open Computer Vision, or OpenCV, to accomplish image capture and processing.

[<img src="https://github.com/Reenforcements/ECE387TacTile/blob/master/Images/OpenCVLogo.png?raw=true" alt="The OpenCV Logo" width=200>](https://opencv.org/about.html)
> OpenCV (Open Source Computer Vision Library) is an open source computer vision and machine learning software library. OpenCV was built to provide a common infrastructure for computer vision applications and to accelerate the use of machine perception in the commercial products[...](https://opencv.org/about.html)

The Raspberry Pi has a Raspberry Pi Camera attached to its underside so it can capture images of documents placed below it. A stream of images are captured using OpenCV's `VideoCapture` class. For each image captured, a `Mat` object is produced which is used to store and manipulate the image.



# Communication

# Servo Control