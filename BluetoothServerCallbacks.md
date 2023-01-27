# BluetoothServerCallbacks Class

The BluetoothServerCallbacks class is a part of an Arduino project that utilizes the NimBLE library to create a BLE server. The class inherits from the NimBLEServerCallbacks class and overrides its methods to handle BLE connection events.

## Members

### Public Members
- `BluetoothServerCallbacks(std::shared_ptr<MotorStateMachine> motorStateMachine)`: Constructor that takes a shared pointer to a MotorStateMachine object.
- `void onConnect(NimBLEServer *pServer)`: Called when a BLE client connects to the server. Turns on an LED and sets the `deviceConnected` variable to true.
- `void onDisconnect(NimBLEServer *pServer)`: Called when a BLE client disconnects from the server. Turns off the LED, sets the `deviceConnected` variable to false and starts advertising again. Additionally set the Speed of MotorStateMachine to 0
- `bool getDeviceConnected()`: Returns the current value of the `deviceConnected` variable.
- `void setDeviceConnected(bool state)`: Sets the value of the `deviceConnected` variable.
- `bool getOldDeviceConnected()`: Returns the current value of the `oldDeviceConnected` variable.
- `void setOldDeviceConnected(bool state)`: Sets the value of the `oldDeviceConnected` variable.

### Private Members
- `bool deviceConnected`: Keeps track of whether a BLE client is currently connected to the server.
- `bool oldDeviceConnected`: Keeps track of whether a BLE client was previously connected to the server.
- `std::shared_ptr<MotorStateMachine> motorStateMachine`: Shared pointer to a MotorStateMachine object.

## Usage

The BluetoothServerCallbacks class is typically used in conjunction with a NimBLEServer object to handle BLE connection events. An instance of the class is passed to the NimBLEServer object's setCallbacks() method, and the onConnect() and onDisconnect() methods are called by the NimBLEServer object when a BLE client connects to or disconnects from the server, respectively.
