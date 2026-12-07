---
title: Individal Block Diagram
tags:
- tag1
- tag2
---

## Overview
A block diagram defines the system architecture of a circuit by mapping signal and power pathways across the design. The diagram identifies the system power source and distributed power levels, maps the signal integration of all sensors and actuators, and highlights key team connections for the addition of other subsystems. 

## Product Requirements
The 9V 3A unregulated voltage supply provides the primary input power for my subsystem. The 5V 1.5A voltage regulator steps down the 9V input into a regulated 5V output to safely power my board and components, which meets the team's voltage requirement. The PIC18F57Q43 microcontroller serves as the central processor for my subsystem, reading the incoming sensor signal, managing the user inputs and indicators, and communicating with the rest of the system. The Motion Sensor detects physical movement and generates an analog signal representing that motion. The Non-Inverting Op Amp conditions and amplifies this analog signal from the motion sensor so that it is scaled properly within the 0–5V range for pin RA0 on the microcontroller to read accurately. The Speaker connected via digital/parallel output from pin RD0, produces an audible alert or feedback tone when triggered by the microcontroller. The Push Button sends a 5V digital input signal to pin RD1, allowing the user to manually interact with, reset, or test the subsystem. The LED, driven by a 5V digital signal from pin RD0, provides immediate visual confirmation of the subsystem's status and alerts. Lastly, Connector 1 sends a 0–5V digital signal from pin RD2 out to pin 2, allowing my subsystem to reliably transmit a simplified signal to the rest of the team's systems.

## Block Diagram 

![Block Diagram](GaryHofflandBlockDiagram5.drawio.png)
