# Room Security Automation System

A digital logic-based room security and automation system designed and simulated in NI Multisim.

## Academic Context

This is an academic project developed as part of my coursework at the University of Liberal Arts Bangladesh (ULAB). I am preserving my academic projects on GitHub as a record of my learning journey, coursework, and progression throughout my studies.

This repository is intended for educational and archival purposes.

## Academic Information

- **Authors:** Moontasir Al Mansur, Ali Arman Sulaim
- **Institution:** University of Liberal Arts Bangladesh (ULAB)
- **Course:** CSE2102 (Digital Logic Design Lab)

## Project Overview

This project combines room security and environmental automation using digital logic circuits.

An 8-bit password is compared with an 8-bit stored password to determine the Correct and Incorrect outputs. Incorrect attempts are tracked using JK flip-flops, and the incorrect-attempt state is displayed using a DCD_HEX_BLUE display.

The automation section uses environmental inputs: darkness and motion are used for light control, and temperature conditions control the air conditioner and heater. Alarm logic is also included for security conditions.

## Features / Functionality

- 8-bit password verification
- Correct password detection
- Incorrect password detection
- Incorrect-attempt tracking
- Incorrect-attempt display
- Alarm generation
- Darkness detection
- Motion detection
- Automatic light control
- Temperature-above-27°C detection
- Temperature-below-14°C detection
- Air-conditioner control
- Heater control

## Technologies / Tools Used

- NI Multisim 14.3
- 74LS-series TTL digital logic ICs
- Digital logic circuit simulation

NI Multisim 14.3 was the verified environment used to open the project.

## Digital Logic Design / Components Used

- **XNOR gates (74LS266):** used for bit-by-bit password comparison.
- **AND gates (74LS08):** used to combine comparison and environmental logic conditions.
- **NOT gate (74LS04):** used for signal inversion.
- **OR gate (74LS32):** used in the alarm logic.
- **JK flip-flops:** used for incorrect-attempt tracking.
- **DCD_HEX_BLUE:** used to display the incorrect-attempt state.
- **Digital input switches:** used to represent password and environmental/sensor inputs.
- **Logic indicators/outputs:** used for Correct, Incorrect, LightBulb, AirCondition, Heater, and Alarm.

## Requirements

- NI Multisim 14.x
- Windows

The project was verified with NI Circuit Design Suite / Multisim 14.3 (14.3.1482.0).

## How to Open / Run

This is a Multisim simulation project rather than a standalone executable program.

1. Install a compatible version of NI Multisim.
2. Open NI Multisim.
3. Open the circuit file:

```
room-security-automation-system.ms14
```

4. Start the circuit simulation.
5. Use the digital input switches to test the password and environmental conditions.
6. Observe the corresponding outputs.

## Circuit Operation

### Password Security

The system accepts an 8-bit password input and compares it with an 8-bit stored password using XNOR gates.

The individual comparison results are combined using AND logic.

When all password bits match, the Correct output is activated.

When the password does not match, the Incorrect output is activated.

Incorrect attempts are tracked using JK flip-flops and represented on the DCD_HEX_BLUE display.

### Room Automation

The environmental section uses:

- DarknessDetector
- MotionDetector
- TemperatureAbove27
- TemperatureBelow14

The darkness and motion conditions are combined to control the LightBulb.

The temperature conditions are used to control:

- AirCondition when the temperature is above 27°C
- Heater when the temperature is below 14°C

### Alarm

The alarm section uses OR logic to generate the Alarm output based on the corresponding security/control signals in the circuit.

## Project Structure

```
room-security-automation-system/
├── room-security-automation-system.ms14
├── README.md
└── .gitignore
```

The `room-security-automation-system.ms14` file is the original Multisim circuit/project file.

## Limitations

- Simulation-based digital logic implementation
- Fixed password configuration
- Digital/simulated sensor inputs rather than physical sensors
- Fixed temperature thresholds
- Requires NI Multisim to open and simulate the project
- Not intended as a production security or automation system

## Future Improvement Possibilities

- Use physical sensors and actuators
- Add a reprogrammable password mechanism
- Add a physical alarm/buzzer
- Integrate a microcontroller
- Add a more advanced user interface
- Use real temperature and motion sensors
