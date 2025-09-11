# Building the Schematic

Below is the entire schematic for the quadcopter, organized in this way to understand where each connection goes. The scematic is only used to know what connections there are, the components are not sized to scale and are not representative of their actual shapes or locations on the board.

![Entire Schematic](../images/EntireQuadSchematic.png)


## Microcontroller Schematic

![Microcontroller Schematic](../images/MicrocontollerScehmatic.png)

Here is the brain of the quadcopter. In the image above, you can see a few decoupling capacitors used for reducing fluctuations and noise in the voltage source and ground. There is also the antenna used to communicate with the remote and the crystal used as the system clock for the quadcopter.

## Power Supply

![Power Supply Schematic](../images/PowerSupplySchematic.png)

The power supply takes the battery voltage (VBAT) and outputs a 3V that will be used for the components on the PCB. There is a nonpolarized decoupling capacitor for VBAT and a nonpolarized and polarized decoupling capacitor for the 3V output.

## Motor Driver

![Motor Driver](../images/MotorDriverSchematic.png)

Here are the four motor drivers. The zener diode is there to protect the motor against a sudden change in current. This is what is known as a flyback diode.

## IMU

![IMU Schematic](../images/IMUSchematic.png)

Here is the Inertial Mass Unit (IMU) schematic. We used the accelerometer and gryroscope to calculate roll, pitch, and yaw readings for the PID controls system. The IMU communicated with the microcontroller via I2C.

## Battery Voltage Meter

![Battery Voltage Schematic](../images/BatteryVoltageMeterSchematic.png)

The voltage divider is used to measure the charge of the batter. We took a minimum and maximum measurement from the batteries we used and mapped them on a scale from 0-100%. This gave us an idea of how full the batteries were, however, we found that the voltage divider was innacurate and really only told us whether it was above or below 50% charge.

## The Next Step
Once the schematic was complete, we went on to [lay out the board.](https://github.com/UCSD-Quadcopter-Class/quadcopter-jingles/blob/main/Progress/Laying%20Out%20the%20Board.md)
