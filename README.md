# GRBL 28BYJ-48 – 3-Axis CNC Motion Controller

## Academic Project

**Course:** Embedded Systems (5th Semester)  
**Institution:** Motilal Nehru National Institute of Technology (MNNIT), Allahabad  
**Department:** Computer Science and Engineering  
**Project Type:** Academic Embedded Systems Project

## Overview

GRBL 28BYJ-48 is a modified version of an existing open-source GRBL-based CNC controller. This project was undertaken as part of the 5th-semester Embedded Systems course in the Computer Science and Engineering department at MNNIT Allahabad.

The objective was to understand embedded systems, microcontroller interfacing, stepper motor control, and CNC motion control by modifying an existing GRBL firmware to support three-axis (X, Y, and Z) movement using 28BYJ-48 stepper motors.

The original project supported two stepper motor axes and an additional servo motor. Our modification extended the motor configuration to support three stepper motor axes using an Arduino UNO and ULN2003 driver modules.

## Project Objectives

- Understand the working principles of embedded systems and microcontrollers.
- Interface 28BYJ-48 stepper motors with an Arduino UNO.
- Control stepper motors using ULN2003 driver modules.
- Modify existing GRBL firmware to support three-axis movement.
- Understand G-code-based CNC motion control.
- Explore hardware-software integration in embedded applications.

## Hardware Components

| Component | Purpose |
|---|---|
| Arduino UNO | Main microcontroller |
| 28BYJ-48 Stepper Motors (3) | X, Y, and Z axis movement |
| ULN2003 Driver Modules (3) | Stepper motor interfacing |
| External Power Supply | Motor power |
| Jumper Wires | Hardware connections |

## Hardware Connections

The three stepper motors are connected to the Arduino UNO through ULN2003 driver modules.

| Axis | Arduino Pins | ULN2003 Inputs |
|---|---|---|
| X-Axis | D2, D3, D4, D5 | IN4, IN3, IN2, IN1 |
| Y-Axis | A0, A1, A2, A3 | IN4, IN3, IN2, IN1 |
| Z-Axis | D8, D9, D12, D13 | IN4, IN3, IN2, IN1 |

## Working Principle

The system uses G-code instructions to control the movement of the CNC machine.

1. G-code commands are sent to the Arduino through a compatible G-code sender.
2. The modified GRBL firmware interprets the commands.
3. The firmware generates the required motor control signals.
4. ULN2003 driver modules control the stepper motor coils.
5. The motors produce movement along the X, Y, and Z axes.

## My Learning Outcomes

Through this academic project, I gained practical exposure to:

- Arduino programming and microcontroller architecture.
- Stepper motor interfacing and control.
- ULN2003 motor driver operation.
- Embedded C/C++ firmware modification.
- G-code interpretation and CNC motion-control concepts.
- Integration of hardware components with embedded software.

## Original Project and Credits

This project is based on the open-source work:

- Original firmware: [ruizivo/GRBL-28byj-48-Servo](https://github.com/ruizivo/GRBL-28byj-48-Servo)
- Servo support reference: [robottini/grbl-servo](https://github.com/robottini/grbl-servo)

The original developers provided the foundation for this modification. Credit goes to them for their contributions.

## Compatibility

- Developed and tested for ATmega328P-based Arduino boards.
- Arduino UNO compatibility.
- Arduino Mega 2560 compatibility has not been verified.

## Future Enhancements

- Implement limit switches and homing functionality.
- Improve motor calibration and positioning accuracy.
- Add emergency stop functionality.
- Develop a graphical CNC control interface.

---

**Developed as part of the Embedded Systems course (5th Semester), Department of Computer Science and Engineering, MNNIT Allahabad.**
