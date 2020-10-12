The main interface with the device is through a TTL UART interface. The baud rate is set to 9600bps by default, however that can be changed in the software, and may provide performance improvements at high speed. 

The current interface is optimized for human readability, and graphing within the Arduino serial plotter, thus it is not very programmatic interface friendly. Commands are sent by entering a single character, see the list below for all the commands, followed optionally by a numerical value, either and integer or float, depending on the command. Note: when sending commands, be sure to disable any line endings, as they can cause faulty parsing. In response, the controller continually prints out a tab separated string of all current information, including instantaneous velocity and acceleration, absolute position, setpoints for position, velocity, and acceleration, commanded output, and motor current draw.

## Command list:
|Command|Argument|Note|
|---|---|---|
|r|integer|Requests a constant position.|
|f|integer|Requests a constant velocity.|
|v|float|Requests a constant acceleration.|
|e|none|Enables motor output, output is enabled by default.|
|w|none|Disables motor output.|
|p|float|Set P channel of currently selected PID controller.|
|i|float|Set I channel of currently selected PID controller.|
|d|float|Set D channel of currently selected PID controller.|
|t|integer or float*|Sets the setpoint of the currently selected PID controller.|
|j|float|Sets the strength of the low pass filter on the instantaneous velocity.|

*When acceleration is selected, the value is parsed as a float. For velocity and position, the value is parsed as an integer.
**Note: None of these values are persistent across microcontroller reboots or resets. To persist them, record the values that work and update them in the PID_Manager.ino file.**