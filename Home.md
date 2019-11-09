Welcome to the robo_car wiki!

# About the Project
One of the easiest ways to explore autonomous driving concepts is to experiment with low-cost mobile robots. That said, I decided to buy an off-the-shelf mobile robot and begin tinkering!

Robot kits: 
* [1st Robot Kit](https://www.amazon.com/gp/product/B07KPZ8RSZ/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1)
* [2nd Robot Kit](https://www.amazon.com/gp/product/B01JYHI2UE/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)

## Overview
To make a system autonomous, the system must implement the following:

* Environment Sensing
* Environment Perception
* Path Planning
* Actuation

Most robotics kits (such as the ones linked above) are intended for children to learn the basics of programming and robotics. Unfortunately this means the microcontrollers and sensors in the kits listed above are inadequate to do the type of closed-loop feedback control I needed. This is when I got the idea to begin creating a robot platform that could be used by college students and professionals to do more advanced research.

## Actuation
I decided to begin by starting at the actuation phase. For the robot's drivetrain, I decided to use a differential drive. Modeling differential drives is well understood and easy to implement. The drive consists of two DC motors, two hall effect wheel speed encoders, and a motor driver.

Components currently used:
* Wheel encoders: https://www.sparkfun.com/products/12629
* Motors: https://www.sparkfun.com/products/13302
* Motor Driver: L298N (likely to be replaced by a more efficient driver)
* Wheels: From 1st Robot kit

My concept uses a FRDM K64F development board to control the actuation. My requirements for this board to handle the following:

