# Bluetooth Class

The Bluetooth class is responsible for initializing and handling BLE communication on the device. It utilizes the NimBLE library to create a BLE server and advertise a service with a write characteristic. 

The class takes in a shared pointer to a MotorStateMachine object, and uses it to update the state of the motor based on incoming data from the BLE characteristic. The class also has callbacks that handle events such as connecting and disconnecting with a BLE client.

## Public Methods
- `Bluetooth(std::shared_ptr<MotorStateMachine> motorStateMachine)`: Constructor that takes in a shared pointer to a MotorStateMachine object.
- `void initialize()`: Initializes BLE, creates a BLE server, starts advertising the service and sets up the pin for the LED.
- `void handleEvents()`: Handles events such as connecting and disconnecting with a BLE client.

## Private Member Variables
- `NimBLEServer *pServer`: Pointer to the BLE server.
- `BluetoothServerCallbacks bluetoothServerCallbacks`: Callback object that handles events related to the BLE server.
- `BluetoothCharacteristicCallbacks bluetoothCharacteristicCallbacks`: Callback object that handles events related to the BLE characteristic.
- `std::shared_ptr<MotorStateMachine> motorStateMachine`: Shared pointer to the MotorStateMachine object that is used to update the state of the motor based on incoming data from the BLE characteristic.
