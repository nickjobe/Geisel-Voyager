# Programming the Hardware

We developed the firmware in the remote and in the quadcopter. There were four files that we used, two .ino files for each piece of firmware, as well as a .h file and a .cpp file for the Jingles library specificaly designed for this project. 

## The Jingles Library

This library is designed so that both the quadcopter and remote are able to communicate. For the quadcopter and the remote to be able to communicate, we sent packets via the antenna. We wanted these packets to carry only necessary information.

### JinglesRemotePacket

This struct contains the signature, yaw, throttle, roll, pitch, disarm, coefficients[3][3], trim[3], and checksum variables that are meant to be sent from the remote to the quadcopter. The signature is a number meant to verify that the packets are coming from our remote instead of some other signal that may be on the same channel. The yaw, throttle, roll, and pitch are readings from the gimbals that will be transfered to the quadcopter. Because the PID coefficients are decimals and we are sending usigned ints, we use a coefficients for each coefficient and their respective axis. The trim is used to account for any hardware discrepencies. We modify these values to acheive stable flight. The checksum is used to confirm a clean transmission of information from the remote to the quadcopter.

### JinglesQuadPacket

This struct only contains a signature, batterPercentage, disarm, and checksum. The only new varibale is the batteryPercentage which is acquired from the voltage divider. 

## The Remote Firmware

The two main components of the remote firmware are the setup and the FSM inside the continuous loop.

### The setup

In the setup, we open the communication and set the baud rate, configure I/O pins, and configure the sensors. 

### The Finite State Machine (FSM)

We made a finite state machine so that the code is readable and easily modified in the future. There are 7 states: UNARMED, CALIBRATE, BATTERY_CHECK, ARMED, TUNE_PID, TUNE_AXIS, and SET_TRIM.

#### UNARMED

This state is meant for safety. The remote sends a disarm signal and the quad does not move. This way any accidental movement of the gimbals won't trigger the motors. From here, we can go into CALIBRATE or ARMED.

#### CALIBRATE

This state is meant to map the min/max gimbal readings to 0-255 for motor control. Not all gimbals are the same and their readings may even change over time, so whenever we feel that our mapping isn't accurate enough, we can simply calibrate the gimbals in this mode.

#### BATTERY_CHECK

This state simply displays the calculated battery percentage from the voltage divider. This however, was not very accurate so we did not use this state often.

#### ARMED

This mode means that any movement in the gimbals may trigger the motors. From this state, we can move into TUNE_AXIS or SET_TRIM.

#### TUNE_AXIS

This mode still allows gimbal communication with the motors. Here, we can choose which axis we want to tune. That is the yaw, roll, or pitch. Once we select an axis, we go to the TUNE_PID state.

#### TUNE_PID

This mode changes the proportional, integral, or derivative k coefficient for the selected axis. This coefficient is changed and trasmitted in real time to allow for tuning while the motors are running.

#### SET_TRIM

Although we have a control system that dictates how strong the motors should run given the angle and gimbal position, the motors themselves are not created equal. To account for the hardware discrepency, we have a trim for each axis for the pilot to have an easier time controlling the quadcopter.

## The Quadcopter Firmware

The quadcopter firmware is mainly the PID control system which will be explained on this [page](https://github.com/UCSD-Quadcopter-Class/quadcopter-jingles/blob/main/Progress/Sensing%20and%20Control.md).
