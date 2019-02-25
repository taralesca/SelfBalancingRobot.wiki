The self-balancing robot relies on processing and redirecting information from MPU6050 to the L298N motor driver, allowing the unit to hold balance on two wheels placed sideways. Response values (fed into L298N) are calculated using [PID](https://en.wikipedia.org/wiki/PID_controller).

## Chassis construction
The chassis could be 3D printed, yet I have decided to design a solid one using wood and metal. The chassis must be balanced (even if not perfectly). Its center of gravity must be as low as possible and the wheels shouldn't be too far or too close to each other.

I've built my chassis from 3 wooden planks and 4 pieces of threaded rod.

## Main Idea

The robot works by converting sensor readings from MPU6050 gyroscope/accelerometer to PID-calculated response values for the motors. If it's leaning forward/backwards, the motors act by simultaneously bursting in the leaning direction.

## Before you start

It's important to calibrate the MPU6050 since every unit has different offsets. You can use this tutorial: https://42bots.com/tutorials/arduino-script-for-mpu-6050-auto-calibration/

The PID values are different for each robot. I have set mine following these steps:
1. Set P, I and D to 0.
2. Start increasing P by 5 until the robot oscillates steadily and does not fall.
3. Start increasing D until the robot stops oscillating.
4. Increase I until the robot responds well to pushing/pulling.



