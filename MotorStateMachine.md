## MotorStateMachine

This class is responsible for controlling the state of a motor. It takes a `std::shared_ptr<MotorDriver>` object as an argument in the constructor, which is used to control the motor. The class has a single public method, `setSpeed(std::int8_t speed)`, which sets the speed of the motor. The class also has an `enum` called `MotorState` which has 4 states: `FORWARD`, `BACKWARD`, `STOPPING`, `STOPPED`. 

#### Public Method
- `setSpeed(std::int8_t speed)`: This method sets the speed of the motor. The speed is passed as an argument, and the method updates the state of the motor based on the current state and the passed speed.

#### Private Method
- `stateForward(std::int8_t speed)`: This method is called when the current state of the motor is `FORWARD`. It checks if the passed speed is less than or equal to 155 and changes the state to `STOPPING` and calls the `stop()` method of the `motorDriver` object if the condition is true.
- `stateBackward(std::int8_t speed)`: This method is called when the current state of the motor is `BACKWARD`. It checks if the passed speed is greater than or equal to -155 and changes the state to `STOPPING` and calls the `stop()` method of the `motorDriver` object if the condition is true.
- `stateStopping(std::int8_t speed)`: This method is called when the current state of the motor is `STOPPING`. It checks if the current time minus the previous time is greater than or equal to 1000 milliseconds and changes the state to `STOPPED` if the condition is true. 
- `stateStopped(std::int8_t speed)`: This method is called when the current state of the motor is `STOPPED`. It checks if the passed speed is greater than 155 and changes the state to `FORWARD` and calls the `forward(speed)` method of the `motorDriver` object if the condition is true. It also checks if the passed speed is less than -155 and changes the state to `BACKWARD` and calls the `backward(speed)` method of the `motorDriver` object if the condition is true.

##### Private Member
- `std::shared_ptr<MotorDriver> motorDriver`: A shared pointer to an instance of the `MotorDriver` class, which is used to control the motor.
- `MotorState currentState`: The current state of the motor.
- `MotorState previousState`: The previous state of the motor.
- `std::uint32_t previousTime`: The previous time when the state was changed.

##### Private Methods
- `void stateForward(std::int8_t speed)`: Method that handles the state when the motor is moving forward.
- `void stateBackward(std::int8_t speed)`: Method that handles the state when the motor is moving backward.
- `void stateStopping(std::int8_t speed)`: Method that handles the state when the motor is stopping.
- `void stateStopped(std::int8_t speed)`: Method that handles the state when the motor is stopped.

