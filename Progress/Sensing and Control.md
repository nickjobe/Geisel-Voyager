# Sensing and Control

Here will be the centerpiece of the quadcopter firmware, the PID control system. This was done in two steps, setting up the filter for usable data, and setting up the PID controls for adjusting motor output.

## Setting Up the Filter

To reduce as much noise as possible, we used the built in filters from the accelerometer and our own complementary filter through software. To set up the accelerometer filters, we configured the registers. The the complementary filter, we calculated the angle using the following formula:

cf_angle = (gain) * (cf_angle + (gyro_raw * RAD_TO_DEG * dt)) + (1-gain) * (acc_angle)

Where:
- cf_angle = Complementary filter angle
- acc_angle = Euler angles from the accelerometer
- gyro_raw = Gyroscope measurement from the acceleromter
- gain = Complementary gain; this determines which term dominates
- dt = the time passed between loops

The gyroscope data is in units of radians per unit time, so we simulate computing an integral by taking the riemann sum of the product of gyroscope angles and the time elapsed between loops. The gain determines which term dominates. There is an importance balance here because the riemann sum has a chance of accumulating and creating a drift. The accelerometer term, however, is very sucseptible to noise, so although the gyroscope term should dominate, the accelerometer term is needed to keep the angle stable and eliminate drift.

## Implementing PID (Proportional, Integral, Derivative)

The following is a picture describing the PID control system.

![Closed Loop](../images/ClosedLoop.png)

The input in the image above are the gimbal readings translated to setpoints that tell the quadcopter the goal for this iteration in the control loop. We then take the difference between the setpoint, trim, and the current quadcopter orientation to find the error.

This error gets put into the PID algorithm which contributes to the proportional, integral, and derivative term. The proportional term is the product of the error and the proportional coefficient. The integral term is the sum of the previous integral term and the error multiplied by the dt or the time of one iteration of the loop. This is also mulitplied by the integral coefficient. The derivative term is the difference between the previous error and current error divided by dt. This is then mulitplied by the derivative coefficient. Once we get all of these terms, we take the sum and this is the actuating value for their respective axis (yaw, roll, pitch). 

The output of the controller feeds into the mixer, which is part of the system. This mixes the throttle, yaw, roll, and pitch actuators into one value for each motor. Since the motor output values are from values of 0-255, any value that exceeds this will be scaled down to avoid any unexpected behavior.
