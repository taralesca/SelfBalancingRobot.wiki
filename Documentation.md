The self-balancing robot relies on processing and redirecting information from **MPU6050** to the **L298N** motor driver, allowing the unit to hold balance on two wheels placed sideways. Response values (fed into **L298N**) are calculated using [PID](https://en.wikipedia.org/wiki/PID_controller).

## Chassis construction
The chassis could be 3D printed, but I have decided to design a solid one using wood and metal. The chassis must be balanced (even if not perfectly). Its center of gravity must be as low as possible and the wheels shouldn't be too far or too close to each other.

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

## Code overview

The balance point is supposed to be 180° if your MPU6050 is parallel to the ground. However, this angle may vary between 175° and 185°, especially if the bot isn't placed on a completely flat surface.
To set this value, disconnect the motors and hold your robot perpendicular to the ground after uncommenting the following line. The balance point is the first value.
```
//~ Serial.print(inputVal); Serial.print(" =>"); Serial.println(responseVal);
```

MPU6050's DMP(Digital Motion Processor) outputs data as quaternions. [Quaternions](https://en.wikipedia.org/wiki/Quaternion) are an algebraic number system (similar to complex numbers) and are used to describe 3D 3-axis rotations. The main advantage of using quaternions, in general, is avoiding [Gimbal Lock](https://en.wikipedia.org/wiki/Gimbal_lock) (this does not apply to our program, however, since we only care about one axis).

```
Quaternion quat;     // [w, x, y, z] - MPU6050 outputs Quaternions
[...]
input.mpu.dmpGetQuaternion(&quat, input.fifoBuffer); 
```
We then turn the quaternion into a gravity vector, and finally into [Yaw, Pitch, Roll](https://en.wikipedia.org/wiki/Aircraft_principal_axes). We only care about the Pitch (_ypr[1]_), because we only need to check if the robot is leaning forward/backwards.
```
// Turn it into gravity vector
input.mpu.dmpGetGravity(&gravity, &quat); 
// Turn gravity into Yaw, Pitch, Roll
input.mpu.dmpGetYawPitchRoll(input.ypr, &quat, &gravity); 

// We use the Pitch to check for forward/backward movement
inputVal = input.ypr[1] * 180/M_PI + 180;
```

The **init** function from Input class sets up the DMP of MPU6050. If the robot hits the PID output limits often, then P, I, and D values must be adjusted. **Changing the limits will not make any difference.**

Another important aspect of the program is the way MPU6050 provides data in variable-sized packets. Once the DMP is ready to provide data, it sends an interrupt via _interrupt pin 0_ (digital pin 2 on Arduino UNO). Data is stored in a FIFO buffer and processed sequentially afterwards.

This is how the program runs:
```
 ... -> Interrupt [data ready] -> Read data -> Compute PID -> Respond by running motors -> ... (repeat) 
```

## The Algorithm

The logic board distinguishes between two states:
1. The robot is perfectly balanced => Stop both motors
2. The robot is falling: 
>* Forward => Start the motors in forward direction.
>* Backwards => Start the motors backwards.

There is also a special state, implemented as a safety measure, which stops both wheels when the robot has fallen. 

## Connection Guide

![](https://i.imgur.com/FdZA4Da.png)