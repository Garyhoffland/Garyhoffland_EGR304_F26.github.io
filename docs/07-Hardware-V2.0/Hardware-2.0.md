## Hardware 2.0

If I were to create a Version 2.0 of my hardware design, there are three specific hardware and layout fixes I would implement after printing, soldering, and testing my current PCB. While my current board successfully met the core assignment requirements, assembly and testing revealed practical issues with component footprints, inter-board cabling, and input power routing that should be resolved in a second revision.

First, I would improve the PCB footprint and termination method for the OPB732 reflective optical sensor. The chosen footprint for the OPB732 only allowed for higher gauge leads, which led to me having to solder smaller leads onto the motion sensors preexisting leads. In Version 2.0, I would replace those individual wire pads with a proper 4-pin keyed, locking connector footprint with wider pad spacing to prevent having to add extra wiring and possibility for shorts. 

Second, I would reverse the pinout orientation of my ribbon connector (J3) to match what was initially planned in my schematic. During the mapping process onto my pcb board I rotated the footprint without realizing I would need to swap my chosen gnd and data pin. A simple fix would be to reorient the ribbon connector or switch around my chosen pins in my schematic and block diagram for any future design. 

Finally, I would fix the power routing to my debug push button (SW1) connected to pin RD1. In the current design, the switch circuit lacked a direct +5V supply trace (or proper pull-up/pull-down configuration) to reliably pull RD1 high when pressed, preventing the microcontroller from consistently registering a clean 5V digital logic transition during standalone testing. Routing a dedicated +5V trace directly to the input side of SW1 alongside its pull-down resistor to ground would ensure the button outputs a reliable 0V-to-5V logic signal every time it is pressed. 

Together, these V2.0 updates would eliminate wiring workarounds, strengthen mechanical reliability, and ensure a simplified debugging process should any more errors develop.
