
The main controller is TinyG along with other accessories. The basic electronic components are: 

### 1. TinyG v8 board

The TinyG project is a multi-axis motion control system. It is designed for CNC applications and other applications that require highly precise motion control. TinyG is meant to be a complete embedded solution for small/medium motor control. 

![IMG_20231219_122103](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/9532e87e-1e48-46f7-9160-90346c82f1d9 {width=40px height=400px} )


Link: [Read more about tinyG](https://github.com/synthetos/TinyG/wiki)

### 2. Controller box

For storing the tinyG board, a controller box is developed.
Version 1: 3D printed controller box is developed .


![Picture5](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/e4716715-8abe-4f5e-9f4d-ae529ddad9f2)


Version 2 : Laser cut box is used to house the board and limit switch also.

![viber_image_2024-04-04_17-27-41-878](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/4a70cba8-2daa-4211-bd0c-699a2be16d56)


### 3. Nema17 motors and parameters

The stepper motors that we have used are 17PM-K374BN01CN model, bipolar type joined with the driver of TinyG board.

The specifications of motors are shown below:   

![Picture11](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/867addc2-fad8-4400-9b60-76b62f637b5d)

### 4. Solenoid Linear actuator

For embossing the dots for braille script, solenoid actuator is used. 12V is needed to activate the solenoid which is controlled by signal.

![Picture1](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/19dd8b27-4da9-426f-a75a-bb9403ed558d)


### 5. Relay switch

Fan output from the TinyG is constant voltage output and has no control using the board. Hence, relay switch is used to provide voltage to solenoid and control the signal also.

![Picture14](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/de9dd7fa-9313-46fb-92a7-e9941beeb730)

### 6. Limit switch

For homing the motors , limit switch are used at the end of axis terminal. Limit switch definition is an electromechanical switch that operates by any physical force or the movement of a machine. These switches are very helpful in detecting the absence or presence of an object, counting, detecting speed, detecting movement range, travel limit, positioning, etc. These switches include three terminals NO (Normally Open), NC (Normally Open) & Common.

![Picture16](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/814cbc4d-5073-4adf-96d1-8663b859a377)
