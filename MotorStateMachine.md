## MotorStateMachine

This class is responsible for controlling the state of a motor. It takes a `std::shared_ptr<MotorDriver>` object as an argument in the constructor, which is used to control the motor. The class has a single public method, `setSpeed(std::int8_t speed)`, which sets the speed of the motor. The class also has an `enum` called `MotorState` which has 4 states: `FORWARD`, `BACKWARD`, `STOPPING`, `STOPPED`. 

#### Public Method
- `setSpeed(std::int8_t speed)`: This method sets the speed of the motor. The speed is passed as an argument, and the method updates the state of the motor based on the current state and the passed speed.

#### Private Method
- `stateForward(std::int8_t speed)`: This method is called when the current state of the motor is `FORWARD`. It checks if the passed speed is less than or equal to 155 and changes the state to `STOPPING` and calls the `stop()` method of the `motorDriver` object if the condition is true.
- `stateBackward(std::int8_t speed)`: This method is called when the current state of the motor is `BACKWARD`. It checks if the passed speed is greater than or equal to -155 and changes the state to `STOPPING` and calls the `stop()` method of the `motorDriver` object if the condition is true.
- `stateStopping(std::int8_t speed)`: This method is called when the current state of the motor is `STOPPING`. It checks if the current time minus the previous time is greater than or equal to 1000 milliseconds and changes the state to `STOPPED` if the condition is true. 
- `stateStopped(std::int8_t speed)`: This method is called when the current state of the motor is `STOPPED`. It checks if the passed speed is greater than 155 and changes the state to `FORWARD` and calls the `forward(speed)` method of the `motorDriver` object if the condition is true. It also checks if the passed speed is less than -155 and changes the state to `BACKWARD` and calls the `backward(speed)` method of the `motorDriver` object if the condition is true.

#### Private Member

std::shared_ptr<MotorDriver> motorDriver; - A shared pointer to an instance of the MotorDriver class. This is used to control the motor's direction and speed.

MotorState currentState; - The current state of the motor. This can be one of the following: FORWARD, BACKWARD, STOPPING, STOPPED.

MotorState previousState; - The previous state of the motor. This is used to determine the direction of the motor when transitioning from the STOPPING state to the STOPPED state.

std::uint32_t previousTime; - The time at which the motor last transitioned to the STOPPING state. This is used to determine when the motor has been stopped for long enough to transition to the STOPPED state.

void stateForward(std::int8_t speed); - This method is called when the current state is FORWARD. It sets the motor's direction to forward and its speed to the given value. If the speed is less than or equal to 155, the motor's state is set to STOPPING and the motor is stopped.

void stateBackward(std::int8_t speed); - This method is called when the current state is BACKWARD. It sets the motor's direction to backward and its speed to the given value. If the speed is greater than or equal to -155, the motor's state is set to STOPPING and the motor is stopped.

void stateStopping(std::int8_t speed); - This method is called when the current state is STOPPING. It stops the motor, and checks if the motor has been stopped for at least 1 second (as determined by the previousTime member variable). If so, the state is set to STOPPED. If the speed is greater than 155 and the previous state was FORWARD, or if the speed is less than -155 and the previous state was BACKWARD, the state is set back to the previous state and the motor's direction and speed are set accordingly.

void stateStopped(std::int8_t speed); - This method is called when the current state is STOPPED. If the speed is greater than 155, the state is set to FORWARD and the motor's direction is set to forward and its speed is set to the given value. If the speed is less than -155, the state is set to BACKWARD and the motor's direction is set to backward and its
