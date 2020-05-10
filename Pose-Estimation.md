## Overview

A main responsibility of the I/O controller (FRDM K64F) is to measure and estimate the robot's inertial states. The measurements are made using the following:

* FXOS8700CQ IMU
* MPU6050 IMU
* Odometry data

## Kalman Filtering
The data is currently used as is. To improve performance, sensor fusion via Kalman filters will be implemented.