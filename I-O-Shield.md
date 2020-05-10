To keep the connections to the I/O controller minimal and also reliable, a PCB is available. The PCB has the same footprint as a typical Arduino Uno shield.

Pin Mappings:
   | Name        | Usage         | K64F Pin | Arduino Uno Pin |
   | ----------- | --------------|----------|-----------------|
   | VBATT_ADC   | Analog Input  |PTB2      | A0              |
   | MOTOR_ENA   | PWM           |PTA2      | D5              |
   | MOTOR_ENB   | PWM           |PTC2      | D6              |
   | MOTOR_AIN1  | DO            |PTD3      | D12             |
   | MOTOR_AIN2  | DO            |PTD1      | D13             |
   | MOTOR_BIN1  | DO            |PTC4      | D9              |
   | MOTOR_BIN2  | DO            |PTC12     | D8              |
   | R_ENCODER   | DI            |PTB9      | D2              |
   | L_ENCODER   | DI            |PTA1      | D3              |
   | MPU6050_SCL | I2C           |PTE24     | A5              |
   | MPU6050_SDA | I2C           |PTE25     | A4              |

Eagle Files:
* [Schematic](https://github.com/djaenicke/robo_car/blob/master/electrical/robo_shield.sch)
* [Board](https://github.com/djaenicke/robo_car/blob/master/electrical/robo_shield.brd)