This page covers the physical design and layout of the PCB and enclosure. The finished enclosure measures 11cm square at the base, and is 32.5mm tall.
## PCB
The main PCB is designed to fit within a 75mm square format, with M3 clearance holes positioned 3.5mm from each corner. 

## Enclosure
The enclosure is made up of two parts, a 3D printed base piece, and a laser cut acrylic top cover.
### Base
The base is 3D printed out of PLA. I printed it on a Creality CR-10 with 0.2mm layer height and 20% infill. The PCB sits in the center, and is screwed onto the piece via M3 screws and four insert nuts, which were glued into their respective holes. The PCB holes are positioned in a square with 68mm sides and a 5.5mm hole size. For the nuts I used, this was a bit large, so I had to glue the nuts in, rather than friction fitting them. The PCB is lifted 5mm from the surface of the piece to allow for clearance of the wires I had to add for the UART interface, so the height could be reduced in version 2.

The outer holes are sized to clear an M3 screw, and are positioned in a square with 100mm sides, measured from the center of each hole. 

![Base View](https://github.com/kk6axq/CLMC/raw/master/media/Base%20Isometric%20View.PNG)

**Base drawing:**

![Hole Pattern](https://github.com/kk6axq/CLMC/raw/master/media/Hole%20Pattern.PNG)
### Top
The top is constructed out of five parts laser cut out of 1/8" acrylic. Each piece has text labeling the pinouts of the various ports and the pieces all slot together using finger joints. I used some acrylic cement to glue them together. The fit was fairly snug, so no additional fasteners were needed to keep the lid on the base for my application. If needed, some tape could be added to the inside of the edge to make the fit tighter, although it is important to keep the lid removable, in case the ATMega328p ever needs to be removed.