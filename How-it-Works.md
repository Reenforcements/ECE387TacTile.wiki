# Overview

The TacTile allows the visually impaired to "see" non-braille documents using a number of technologies. Image capture and processing is performed by a Raspberry Pi running OpenCV 3. The Raspberry Pi sends the processed data to the Arduino using the I2C protocol. The Arduino controls the 25 servo motors through two I2C PWM servo driver boards to create the tactile array.

# Usage

Insert how to use here.

# Image Capture and Processing

The Raspberry Pi uses a library called Open Computer Vision, or OpenCV, to accomplish image capture and processing.

[<img src="https://github.com/Reenforcements/ECE387TacTile/blob/master/Images/OpenCVLogo.png?raw=true" alt="The OpenCV Logo" width=200>](https://opencv.org/about.html)
> OpenCV (Open Source Computer Vision Library) is an open source computer vision and machine learning software library. OpenCV was built to provide a common infrastructure for computer vision applications and to accelerate the use of machine perception in the commercial products[...](https://opencv.org/about.html)

The Raspberry Pi has a Raspberry Pi Camera attached to its underside so it can capture images of documents placed below it.

<img src="https://github.com/Reenforcements/ECE387TacTile/blob/master/Images/IMG_1017.jpg?raw=true" alt="The Raspberry Pi, camera, and document to be viewed." width=600>

A stream of images are captured using OpenCV's `VideoCapture` class. For each image captured, a `Mat` object is produced which is used to store and manipulate the image. `Mat` is a fundamental class in OpenCV and is used throughout the library. Here, the `Mat` objects store BGR color images (blue green red). An instance of the `Decimator` class (part of TacTile) calls the appropriate OpenCV methods to process each `Mat`. First, the zoom is applied to the image by cropping out the center of the image. The more the user is zoomed in, the smaller the rectangle cropped out of the original image. If the user is not zoomed in at all, the image is left untouched. Next, if the user has selected a color of interest for the document they're viewing, the appropriate channel is extracted from the original image, producing a black and white image. If no color of interest is selected, the full color image is converted to black and white, taking all colors into account. Next, the image is scaled down to be 5x5 pixels, one pixel for each pin in the tactile array. Each pixel's intensity will correspond to the height of a single pin in the array. The brighter the pixel, the higher the pin. For display purposes, the image is then upsampled and displayed in a window. The software can also create a higher resolution output image that the 5x5 array could not accommodate for display and demo purposes.



# Communication
Communication was originally handled by hardware I2C on both the Arduino and the Pi. On the Pi this was handled by the SMBus system which made sending and receiving data easy by letting the I2C port look like file. Simple read() and write() functions could be called on this special file. On the Arduino side of things hardware I2C added many advantages such as speed and hardware based interrupts. Unfortunately it was found that this mode of communication would not work due to the servo controller chips also using hardware based I2C. It was thought that we could simply port the driver that talks to the servo controllers to use software I2C. This produced unwanted jitter in the motors and was also scrapped in the the final revision. What was settled on was to use the Pi's serial COM port to handle communication. When you plug the Arduino 
into the Pi it recognizes it under the ```/dev/tty*``` directory. Then, like SMBus, you can simply call read() and write() functions on this special device file and serial communication can be received. To handle the reading and writing we used wiringPi's serial library which mimics the Arduino's Serial quite well. On the Arduino side of things we use Serial.Event() to check if there is any bytes waiting on the serial bus. This function is sorta like an interrupt in the way it only gets called if data is on the bus, however it gets called in between loop() iterations. 

# Servo Control
The "final mile" of the system is the arduino based servo array; where the data transmitted by the raspberry pi is converted into output heights. Incoming data is stored in a matrix representing the physical output system as it arrives. After the new data is stored, it is  converted from single byte intensity ratings(0 to 255) to pwm pulse lengths (0 to 4096) and sent on to the PCA9685 motor controller using an I2C connection. 

# Mechanical

Each servo is encased in a 3D printed device that turns the rotational motion into linear motion. This linear motion is used to push each pin (colored gray in the CAD below) up and down. Each pin travels through its own tube from the top of the servo assembly to the array of pins at the top. This helps ensure the pin can't bend along the way, which would change the length that the pin extends out the top. This helps keep the pin heights more accurate.

![](https://github.com/Reenforcements/ECE387TacTile/blob/master/Images/ThreeServos.png?raw=true)
![](https://github.com/Reenforcements/ECE387TacTile/blob/master/Images/IMG_1027.jpg?raw=true)