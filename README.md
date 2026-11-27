# Overcurrent / Overvoltage Protection PCB

A protection board designed for the RoverX rover team. It detects overcurrent with an inline current sensor and trips using a control circuit built from discrete analog components.

![Protection PCB](images/pcb.png)

## Overview
The board senses current through an inline current sensor. The control logic is built from discrete analog parts (op-amps and BJTs) with no microcontroller, so the protection response does not depend on firmware. The circuit was simulated in LTspice and the board was laid out in KiCad.

## How it works
The current sensor gives out an analog value which is used with a comparator to "trip" the circuit with a trim pot for control. A BJT controls the output and a relay is connected to the board. A fault reset timer circuit is also included which controls the amount of time after which the line comes back.

## Results
- Simulation: The circuit can disconnect the high side in a reliable manner when the load is stepped (current source used a current sink). The timer circuit works as intended.
- Bench testing: **pending**

## What I learned
- Current Sensor selection: I learned about the different kind of current sensors and their accompanying components. Hall effect was considered but scratched due to high price.
- The Timer circuit was designed separately at first and works like a unit that can be attached to any trigger signal.
- The biggest hurdle was thermal dissipation. MOSFETs were considered for line switching at the beginning, the high RDSon of transistors of the required amperage was not available. 
- First iteration of the circuit did not have hysteresis causing a lot of noise and the circuit not functioning properly 

## Status
Designed and simulated. Bench testing pending.

## Tools
KiCad, LTspice

## Next steps
- Bench test and document measured vs simulated behaviour
