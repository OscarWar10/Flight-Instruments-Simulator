**Language:** 🇺🇸 English | [🇪🇸 Español](README.md)

# Real-Time Flight Parameter Monitoring Simulator

This project was developed as part of my Bachelor's Thesis for the Bachelor's Degree in Computer Engineering.

The main objective of the project is to design and implement a simulator that enables real-time monitoring of flight parameters through the integration of embedded systems, sensors, wireless communication and graphical visualization applications.

The system consists of an aircraft model equipped with an ESP32 Microcontroller, an Inertial Measurement Unit (IMU), a Potentiometer and a Joystick. The ESP32 acquires sensor data, processes it and wirelessly transmits the information via Wi-Fi using the UDP protocol to two independent applications.

## 1. Hardware and Data Acquisition.
The model incorporates the hardware responsible for collecting the information required by the simulator.

Communication between the ESP32 and the IMU is carried out using the I²C protocol. In addition, the potentiometer provides additional inputs for the Airspeed Indicator and Vertical Speed Indicator, which cannot be driven using data acquired by the IMU. On the other hand, the control surfaces are operated using the joystick, aiming to simulate the operation of a joystick or yoke found in a real aircraft.

The following circuit is intended to be installed inside the model, with the IMU positioned longitudinally along the aircraft fuselage.

<p align="center">   
  <img width="500" src="/Simulator-FYP/Media/HW.png"> 
</p>

## 2. Flight Instrument Simulator - SIV.
An application developed in MATLAB/Simulink that displays the six primary flight instruments (Six Pack): Airspeed Indicator, Attitude Indicator, Altimeter, Heading Indicator, Vertical Speed Indicator and Turn Coordinator.

The orientation and movements applied to the model, as well as the potentiometer input, are reflected in the information displayed by these instruments.

The data provided by the sensors cannot be used directly by the simulator to drive the instruments. Calculations must be performed on this data to obtain measurements such as the aircraft's attitude or heading. These calculations include trigonometric operations, time integration, complementary filtering, sensor calibration and output smoothing.

<p align="center">   
  <img width="500" src="/Simulator-FYP/Media/SIV.png"> 
</p>

## 3. Control Surface Simulator - SSC.
An application developed in Python using PyQt, consisting of a UI inspired by the Flight Controls (F/CTL) page of the Airbus ECAM system, which displays the real-time position of the control surfaces: Ailerons, Elevators, Rudder and Spoilers.

The joystick controls the movement of the surfaces, which is dynamically represented in the UI.

The application uses a UDP socket to receive data from the ESP32. It also performs data preprocessing, including outlier removal, normalization and dead-zone removal. In addition to this preprocessing, the UI is periodically updated using QTimer.

<p align="center">
  <img width="500" src="/Simulator-FYP/Media/SSC.png">
</p>

##

The project demonstrates the integration of hardware and software for acquiring, processing, transmitting and visualizing flight parameters in real time.

### ***Technologies Used:***
- *Microcontroller: ESP32-WROOM-32, 38 pins.*
- *Sensors: Pololu AltIMU-10 v5 (accelerometer, gyroscope, magnetometer and barometer), potentiometer and PS2 joystick.*
- *Programming languages: Arduino, Python and MATLAB.*
- *Communication protocols: I²C and UDP.*
- *Signal processing: Complementary filter, hard-iron magnetometer calibration and tilt compensation.*


