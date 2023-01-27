# BluetoothCharacteristicCallbacks Class

The `BluetoothCharacteristicCallbacks` class is a subclass of `NimBLECharacteristicCallbacks` and is used to handle BLE (Bluetooth Low Energy) characteristics events. 

## Methods

### BluetoothCharacteristicCallbacks(std::shared_ptr<MotorStateMachine> motorStateMachine)

The constructor of the class takes a shared pointer to `MotorStateMachine` as an argument. This object is used to control the state of the motor based on the data received from the BLE characteristic.

### void onWrite(NimBLECharacteristic *pCharacteristic)

This method is called when there is a write event on the BLE characteristic. It retrieves the data from the characteristic, processes it and sets the speed of the motor. The data received is expected to be in the format "motorx" where x is a number between -255 and 255 representing the speed of the motor.

## Variables

### std::shared_ptr<MotorStateMachine> motorStateMachine

This variable holds a shared pointer to the `MotorStateMachine` object passed in the constructor. It is used to control the state of the motor based on the data received from the BLE characteristic.

