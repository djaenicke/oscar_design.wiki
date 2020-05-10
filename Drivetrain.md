## Overview
For the robot's drivetrain, a differential drive is utilized. Modeling differential drives is well understood and easy to implement. The drive consists of two DC motors, two hall effect wheel speed encoders, and a motor driver.

## Motors
The motors used are hobby gearmotors from DAGU (sometimes called TT motors). These motors are different from the typical TT motor as they have two shafts. One shaft is on the output of the gearbox and is meant for attaching a wheel. The other shaft is directly attached to the motor and is used specifically for attaching an encoder. Since the shaft rotates 48 times for every one wheel rotation, having an encoder directly on the motor shaft provides a higher resolution speed measurement.

Purchasing Link: https://www.sparkfun.com/products/12629

## Wheel Encoders
The wheel encoders (sold as a kit) are also from DAGU and are designed to work with the motors. The wheel encoder is actually two pieces - a neodymium 8-pole magnet with a rubber hub and a hall-effect sensor. For each revolution of the magnet, 4 pulses are generated on the hall-effect sensor output. Since the motors are geared 48:1, the hall-effect sensor output will show 192 pulses (4*48) for each revolution of the wheel.

Purchasing Link: https://www.sparkfun.com/products/12629

## Motor Driver
The motors are driven by the Adafruit TB6612 1.2A DC/Stepper Motor Driver Breakout Board. The breakout board can be purchased directly from Adafruit or another distributor.

## Wheels
Any 65mm diameter wheels that fit the shafts of the motors will work.

Purchasing Link: https://www.sparkfun.com/products/13259
