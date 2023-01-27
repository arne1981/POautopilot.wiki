# Autopilot Motor Driver

The code above is for an Autopilot Motor Driver, it is using the Arduino framework and is written in C++.

## Included Libraries
- Arduino.h: The main include file for the Arduino SDK. It includes all the definitions for the various types and constants used in the Arduino language.
- memory: The C++ Standard Template Library (STL) header <memory> provides several classes and functions to manage dynamic memory, such as std::shared_ptr.
- DebugSerial.h: A custom library for debugging through serial communication.
- MotorDriver.h: A custom library for controlling the motor driver.
- MotorStateMachine.h: A custom library for managing the state of the motor.
- Bluetooth.h: A custom library for handling Bluetooth communication.

## Variables
- motorDriver: A shared pointer to an instance of the MotorDriver class.
- motorStateMachine: A shared pointer to an instance of the MotorStateMachine class, it takes motorDriver as a constructor parameter.
- bluetooth: A shared pointer to an instance of the Bluetooth class, it takes motorStateMachine as a constructor parameter.

## Methods
- setup(): This function is called once when the Arduino board starts up. It sets the debug mode to true, starts the serial communication at a baud rate of 9600 and initializes the bluetooth communication.
- loop(): This function is called repeatedly by the Arduino main loop. It handles any incoming bluetooth events.
