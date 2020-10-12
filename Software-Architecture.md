I designed the software to be modular and independent, with each component communicating through getter/setter functions that can be easily rebound to a different backend. These are the high level components:
* **Command interface:** UART communication and data reporting.
* **Encoder processing:** Reads quadrature encoder and keeps count of current encoder position.
* **Instantaneous calculation:** Calculates instantaneous velocity and acceleration.
* **Motor control:** Interfaces with motor controller and converts commanded position to pin level outputs.
* **PID manager:** Handles the PID controllers, as well as tuning and controller selection.

## Command interface:
This module is fairly straightforward. It loops over the the Serial buffer to process any commands, and outputs all the current diagnostic information on position, acceleration, and velocity.

## Encoder processing:
This module abstracts the low level interrupt handling to a high level getter function. It uses [Pin Change Interrupts](https://thewanderingengineer.com/2014/08/11/arduino-pin-change-interrupts/) to process state changes on the two quadrature input pins (pins 8 and 9 in the Arduino environment). A lookup table is then used to compare the previous state to the current state and determine the change in rotation. The lookup table also enables tracking of "impossible" states, where the encoder appears to have transitioned between two impossible states (i.e. state 1 to state 3 without stopping at state 2). This can be caused by the processor not noticing a state change, for example during Serial communications when interrupts may be disabled. Finally, the functions `get_raw_count()` and `get_rotations()` provide the raw and rotational positions, respectively, to other modules.

## Instantaneous calculation:
This module is activated by calling `calculate_instantaneous()` which then runs a timing check to only process data every 20ms. This corresponds to a 50 Hz update rate. At the time when the update rate is met, the change in encoder position is measured, as well as the elapsed time. The velocity is then calculated and passed through a low pass filter to reduce jitter. This jitter is not a large issue with velocity, however it can cause massive inaccuracies in acceleration if not properly tuned. Acceleration is then calculated as the velocity divided by the change in time, providing a result in ticks per second squared. These values are then accessible through the getters `get_inst_velocity()` and `get_inst_acceleration()`. 

## Motor control:
This module takes an input command, an integer between -255 and 255, and converts this to direction and PWM signals that control the VNH5019. It will send an error message to the Serial terminal if the input is out of range. It also reports current draw from the VNH5019's current sense pin. 

## PID manager:
The PID manager controls 3 separate PID controllers, one each for position, velocity, and acceleration. Each has its own hard coded tuning values in the `PID_Manager.ino` file which are loaded when the microcontroller starts. The majority of the PID manager code is getter/setter functions for the various tuning values. The main PID loop is controller within the `update_pid()` function, which by default runs with a time loop so it processes data at 50 Hz. This then triggers a calculation of the instantaneous velocity and acceleration, and the currently selected controller is fed the error. The functions `constant_pos(long setpoint)`, `constant_vel(float vel)`, and `constant_acc(float acc)` are used to set the setpoint of the desired controller, and also activate that controller for future use. The function `get_pid_output()` returns the output of the currently activated controller and is used to drive the motor output.

## Configuration:
Each module has configuration options that can be changed depending on the hardware and software setup. Those options are generally documented at the top of each respective file.  
## Dependencies:
The software is completely self contained, aside from the [PIDArduino library](https://github.com/DonnyCraft1/PIDArduino).
