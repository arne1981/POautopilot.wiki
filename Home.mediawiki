# MotorDriver Class

This class is responsible for controlling the motor of the device. It provides methods to initialize the motor, stop it, make it rotate forward and backward. 

## Properties

- PWM_PIN: The pin number connected to the PWM input of the motor driver
- DIR_PIN: The pin number connected to the direction input of the motor driver
- PWM_FREQ: The frequency of the PWM signal
- PWM_RESOLUTION: The resolution of the PWM signal
- PWM_CHANNEL: The channel of the PWM signal

## Methods

### void MotorDriver::initialize()

This method initializes the motor driver by setting the pin modes and the PWM settings

### void MotorDriver::stop()

This method stops the motor by setting the PWM pin to LOW

### void MotorDriver::forward(std::int8_t speed)

This method makes the motor rotate forward with the specified speed.
- speed: The speed of the motor, a value between 0 and 255

### void MotorDriver::backward(std::int8_t speed)

This method makes the motor rotate backward with the specified speed.
- speed: The speed of the motor, a value between 0 and 255
