# BluetoothCharacteristicCallbacks
The BluetoothCharacteristicCallbacks class is a callback class for handling writes to a Bluetooth Low Energy (BLE) characteristic. It is used in conjunction with the NimBLE library for Arduino and is specifically designed to work with a NimBLECharacteristic object.

## Class Methods
BluetoothCharacteristicCallbacks(std::shared_ptr<MotorStateMachine> motorStateMachine)
This is the constructor for the BluetoothCharacteristicCallbacks class. It takes in a single argument of type std::shared_ptr<MotorStateMachine> which is used to set the motorStateMachine member variable. This variable is used to control the speed of a motor, as specified in the onWrite method.

### void onWrite(NimBLECharacteristic *pCharacteristic)
This method is called whenever there is a write to the characteristic the BluetoothCharacteristicCallbacks object is associated with. It takes in a single argument of type NimBLECharacteristic *, which is the characteristic that was written to.

The method reads the value of the characteristic, which should be a string with the format "motorX" where X is an integer between -100 and 100. The method will then parse the string to extract the motor speed and call the setSpeed method on the motorStateMachine object with the extracted speed.

## Class Member Variables
std::shared_ptr<MotorStateMachine> motorStateMachine
This is a shared pointer to a MotorStateMachine object. It is used to control the speed of a motor, as specified in the onWrite method.

The class is designed to work with a NimBLECharacteristic object and it is specifically designed to work with a MotorStateMachine object. This class listen for writes to a BLE characteristic, and when a write is recieved, it will parse the recieved string and extract the motor speed, then it will call the setSpeed method on the motorStateMachine object with the extracted speed.