Welcome to the robo_car wiki!

# About the Project
One of the easiest ways to explore autonomous driving concepts is to experiment with low-cost mobile robots. That said, I decided to buy off-the-shelf mobile robots and begin tinkering!

Robot kits: 
* [1st Robot Kit](https://www.amazon.com/gp/product/B07KPZ8RSZ/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1)
* [2nd Robot Kit](https://www.amazon.com/gp/product/B01JYHI2UE/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)

## Overview
To make a system autonomous, the system must implement the following:

* Environment and Self Sensing
* Environment and Self Perception
* Path Planning
* Actuation

Most robotics kits (such as the ones linked above) are intended for children to learn the basics of programming and robotics. Unfortunately this means the microcontrollers and sensors are typically inadequate to do any of the above mentioned concepts at the level I desired. This is when I got the idea to begin creating a low-cost robot platform that could be used by college students and professionals to do more advanced research.

## Actuation
I decided to begin by starting at the actuation phase. 

### Drivetrain
For the robot's drivetrain, I decided to use a differential drive. Modeling differential drives is well understood and easy to implement. The drive consists of two DC motors, two hall effect wheel speed encoders, and a motor driver.

Components currently used:
* Wheel encoders: https://www.sparkfun.com/products/12629
* Motors: https://www.sparkfun.com/products/13302
* Motor Driver: TB6612 https://www.amazon.com/Adafruit-TB6612-Stepper-Driver-Breakout/dp/B00VY32VU4/ref=sr_1_7?dchild=1&keywords=TB6612&qid=1589134018&s=electronics&sr=1-7
* Wheels: From 1st Robot kit

### Controls
My concept uses a FRDM K64F development board to control the actuation. My initial requirements for this board were to handle the following tasks:

* Measure the wheel speeds via the wheel encoders (period measurement method)
* Perform digital low pass filtering on the wheel speed measurements
* Measure the battery supply voltage to determine actuation range
* Perform digital low pass filtering on the battery voltage measurement
* Implement logging via UART and/or SD card
* Implement two PID controllers for the two wheels
* Accept user commands via UART interface
* Implement a go-to-point controller for moving to a new (X,Y) coordinate in the global frame

While an Arduino could handle most of these tasks, the FRDM K64F has more I/O and uses an ARM M4 cortex running at 120MHz. The extra I/O and clock cycles will allow room for expansion.

## Robot State Estimation
Another responsibility of the FRDM K64F is to measure and estimate the robot's inertial states. This is achieved by using the following sensors:

* FXOS8700CQ
* MPU6050
* Odometry data

The data is currently used as is. To improve performance, sensor fusion via Kalman filters will be implemented.

## Sensing, Perception, and Path Planning
### Sensing
The full sensor suite for the robot is still undecided. I would like to equip the robot with a front facing camera and a 360 degree lidar.

Lidar - http://www.slamtec.com/en/lidar/a1

### Peception and Path Planning
A Raspberry Pi or similar microprocessor capable of running Ubuntu and ROS will be used to handle the perception and path planning. The microprocessor will interact with the K64F via a serial link that will allow two way communication.

## Next steps
1. Finalize the hardware design including the sensor suite
2. Create a shield for the FRDM K64F to reduce wiring
3. Create a CAD drawing of the robot base plates

