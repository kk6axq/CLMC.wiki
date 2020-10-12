The project currently meets the criteria specified to satisfy the honors enrichment contract, however there are several ways to expand upon and improve the current feature set.

## Features:
* Control a motor at 12V up to 12A. _This hasn't been fully tested with the PCB trace size, although the motor controller is sized for it._
* Achieve commanded velocity, acceleration, or position within 1 second of command.
* Report current velocity, position, and acceleration.
* Control hardware fits within 4"x4"x2" enclosure.
* Can be powered on a single 12V supply.

## Improvements:
There are a number of improvements that could be made, both on hardware and software.
### Hardware:
* **Replace ICSP header with a UART + Reset header.** The ICSP header is only useful for burning the bootloader, and can't be used to program the ATMega328p.
* **Enlarge through holes for fuse.** Currently the fuse holder I purchased cannot fit in the two holes on the PCB, so the holes need to be enlarged, or a different fuse needs to be incorporated.
* **Add reverse current protection.** The VNH5019 breakout has built-in reverse current protection, however there is no protection for the microcontroller side of the board.
* **Fix the pin assignments on the reset button.** On the PCB layout, the pins on the momentary switch were assigned incorrectly, requiring a replacement SMD part.
* **Consolidate the connectors to two sides of the board, for ease in manufacturing.** Currently, there are connectors that stick over the edge on three sides of the board, making it impossible to hold in a vise.
* **Update footprint for VNH5019 breakout.** The footprint that is currently used works, but the output pads are slightly out of alignment, and could cause shorts if the area around the pads is not rubbed out.
### Software:
* **Add support for commanding position in rotations, rather than ticks.** Currently the system can only be controller in encoder tick units, requiring the user to know the number of ticks per rotation. 
* **Add torque calculation.** The system has current measuring capabilities, so it should be possible to calculate torque from current, voltage, and rotation speed/position. 
* **Add EEPROM storage of tuning values.** Currently, the system cannot make updated tuning values persistent without reflashing the IC. It should be possible to add EEPROM storage and retrieval for persistent PID tunes.
* **Implement automatic tuning/configuration.** Currently, features like syncing the rotation direction of the encoder and motor can only be done manually. This could be easily done by the microcontroller, in addition to possibly achieving a basic tune profile.
* **Add support for AS5048B.** I planned to use the AS5048B for position reporting, however I instead focused on a simpler quadrature encoder. The hardware has a port to support the sensor, there would just need to be an updated version of the `Encoder_Processing.ino` file.
