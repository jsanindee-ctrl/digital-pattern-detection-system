# Digital Pattern Detection System

A synchronous digital system designed to generate pseudo-random 4-bit binary data, convert it into a serial bit stream, and detect a predefined binary pattern (1010) using a Mealy Finite State Machine (FSM).

## Project Overview

The system combines sequential digital circuits to generate, transmit, and detect a specific binary pattern. It uses a Pseudo-Random Number Generator (PRNG) to generate 4-bit binary data, a Parallel-In Serial-Out (PISO) shift register to transmit the data serially, and a Mealy FSM to detect the target pattern 1010.

The project covers digital logic design, circuit simulation, hardware implementation, PCB development, and physical testing.

## system Architecture

The system consists of the following main modules:

* Clock and Frequency Divider – Provides synchronized clock signals and divides the main clock frequency by four to coordinate pattern generation.
* Pseudo-Random Number Generator (PRNG) – Generates pseudo-random 4-bit binary data using D flip-flops and XOR  logic.
* PISO Shift Register – Loads the generated 4-bit data in parallel and converts it into a serial bit stream.
* Enable Generator – Controls the loading and shifting operations of the PISO shift register.
* Mealy FSM Pattern Detector – Processes the incoming serial data and detects the predefined binary sequence 1010.
* Detection Output – Activates an LED when the target binary pattern is detected.

## Working Principle


The system begins by generating a pseudo-random 4-bit binary value using the PRNG. This data is then loaded into the PISO shift register, which converts the parallel data into a serial bit stream by shifting out one bit at a time. The Mealy FSM receives and evaluates the incoming serial data to detect the predefined binary pattern 1010. When the pattern is detected, the FSM generates a HIGH output, activating the detection LED to indicate successful pattern recognition. The FSM uses non-overlapping pattern detection, meaning that after detecting 1010, it returns to its initial state and continues searching for the next occurrence.

## Key Features

* Pseudo-random 4-bit binary pattern generation
* Parallel-to-serial data conversion
* Synchronous digital circuit operation
* Mealy FSM-based binary pattern detection
* Non-overlapping detection of the sequence 1010
* Integrated circuit simulation and physical hardware implementation
* LED-based pattern detection indication

##  Simulation and Testing

The system was simulated using Proteus Design Suite. Each module was tested individually before integrating the complete system. Testing covered PRNG generation, PISO loading and shifting, FSM state transitions, pattern detection, clock synchronization, and overall system operation. The complete circuit was also tested through physical hardware implementation.

## Hardware Implementation

The system was physically implemented using digital logic components. A PCB was designed and fabricated, and a 3D-printed enclosure was developed to house the electronic components. An LED was used to indicate successful detection of the target binary pattern 1010.

## Team Project

This project was collaboratively developed by a team of three members. My contribution focused on system integration, Proteus simulation, clock synchronization, and functional testing to verify accurate detection of the binary pattern `1010`.
