Welcome to the robo_car wiki!

# About the Project
One of the easiest ways to explore robotics is to experiment with low-cost mobile robots. These robots are great for kids and aspiring engineers to begin learning fundamentals.

Here's an example of such a kit I purchased:
* https://www.amazon.com/gp/product/B07KPZ8RSZ/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1

One major downside of these types of kits is they don't allow for autonomous control, i.e. they lack the sensors and compute capability. To achieve any type of autonomy, more expensive kits costing hundreds of dollars are necessary. Instead of purchasing one of those kits, I decided to kick off an open source project for developing a robot platform with similar capability.

## Project Goal
The goal of this project is to have a robot platform that is capable of:

* Environment and Self Sensing
* Environment and Self Perception
* Path Planning
* Actuation

## Hardware

* [Parts List](https://github.com/djaenicke/robo_car/wiki/Parts-List)
* [The Brains](https://github.com/djaenicke/robo_car/wiki/The-Brains)
* [I/O Shield](https://github.com/djaenicke/robo_car/wiki/IO-Controller-Shield)
* [Drivetrain](https://github.com/djaenicke/robo_car/wiki/Drivetrain)
* [Mechanical](https://github.com/djaenicke/robo_car/wiki/Mechanical)

## Software

* [Robot State Estimation]()
* [Environment Sensing]()
* [Path Planning]()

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

### Perception and Path Planning
A Raspberry Pi or similar microprocessor capable of running Ubuntu and ROS will be used to handle the perception and path planning. The microprocessor will interact with the K64F via a serial link that will allow two way communication.
