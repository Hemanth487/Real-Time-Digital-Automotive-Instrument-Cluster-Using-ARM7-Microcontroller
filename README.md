# Real-Time-Digital-Automotive-Instrument-Cluster-Using-ARM7-Microcontroller
An embedded automotive system built on the LPC2129 ARM7 microcontroller that acquires real-time vehicle parameters—such as engine temperature, fuel level, speed, and RPM—via ADC and external interrupts.

## Project Overview

The Real-Time Digital Automotive Instrument Cluster is an embedded systems project developed using the LPC2129 ARM7 microcontroller. The system monitors and displays essential vehicle parameters such as temperature, fuel level, vehicle speed and engine RPM using interfaced sensors. The LPC2129 microcontroller reads sensor values through its ADC channels and processes the data using Embedded C programming. External interrupts are used to handle event-based operations. CAN (Controller Area Network) communication is implemented to transmit multiple sensor values between the transmitter and receiver microcontrollers. The receiver processes the received CAN data and displays the vehicle parameters through UART serial communication on a Linux-based PC terminal. The project demonstrates real-time sensor monitoring, microcontroller interfacing, CAN communication, UART communication and interrupt handling for automotive applications.

## Components Used

- LPC2129 ARM7 Microcontroller
- LPC2129 Development Boards (Transmitter and Receiver)
- Temperature Sensor
- Fuel Level Sensor / Potentiometer
- Speed Sensor
- CAN Protocal
- UART Serial Communication Interface
- LEDs 

## Software Used

- Embedded C
- Keil µVision IDE
- Flash Magic
- Proteus (for circuit simulation, if used)

## Build and Run

### Embedded System (LPC2129)

1. Open the project in Keil µVision.
2. Select the LPC2129 ARM7 microcontroller.
3. Add the required sensor driver and communication source files.
4. Configure ADC channels for sensor data acquisition.
5. Configure GPIO pins and external interrupts.
6. Initialize CAN communication and configure the baud rate.
7. Build the project and generate the HEX file.
8. Program the LPC2129 boards using Flash Magic.
9. Connect the sensors and CAN transceiver modules to the development boards.
10. Test sensor data acquisition and CAN data transmission between transmitter and receiver boards.

### Keil System

1. Connect the receiver LPC2129 board to the UART serial communication.
2. Open the serial terminal.
3. Configure the appropriate UART port and baud rate.
4. Receive and monitor the sensor data transmitted through CAN.
5. Verify the real-time temperature, fuel level, speed and other vehicle parameters.

## Features

- Real-time automotive parameter monitoring.
- Temperature and fuel level measurement.
- Vehicle speed and engine RPM monitoring.a
- ADC-based sensor data acquisition.
- CAN-based communication between microcontrollers.
- Multiple sensor values transmitted using a single CAN data frame.
- UART-based serial data monitoring.
- External interrupt handling.
- Modular Embedded C driver development.

## Project Objective

The main objective of this project is to develop a real-time digital automotive instrument cluster using the LPC2129 ARM7 microcontroller. The system monitors important vehicle parameters, processes sensor data and transfers multiple sensor values through CAN communication. It aims to provide reliable real-time vehicle information, improve monitoring accuracy and demonstrate automotive embedded system communication and interfacing concepts.
