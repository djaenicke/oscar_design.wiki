## The Brains

The robot platform utilizes two computers - one for low level tasks and another for higher level tasks. The low level computer is referred to as the I/O Controller whereas the other computer is called the Master Controller.

## I/O Controller

A FRDM K64F Development Board is used as the I/O Controller. The I/O Controller implements the following functions:

1. Closed-loop control of the drive motors
2. Inertial sensing
3. Pose estimation
4. Go-to-point control

I/O Controller Software: https://github.com/djaenicke/k64f_robo_car

The specifics of the K64F can be found at: 
* https://www.nxp.com/design/development-boards/freedom-development-boards/mcu-boards/freedom-development-platform-for-kinetis-k64-k63-and-k24-mcus:FRDM-K64F


## Master Controller (TBD)

