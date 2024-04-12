The basic layout of electronics circuit is presented below.

<img src=" https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/bddf5ea6-1605-4b42-89c3-6fb4a596e6a9" width="400">


The main controller is TinyG along with other accessories. The basic electronic components are: 

### 1. TinyG v8 board

The TinyG project is a multi-axis motion control system. It is designed for CNC applications and other applications that require highly precise motion control. TinyG is meant to be a complete embedded solution for small/medium motor control. 

<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/9532e87e-1e48-46f7-9160-90346c82f1d9" width="400">

While operating the board, different difficulties are encountered and solved simultaneously. One the problem encountered was :
 
[Spdir was continiously flashing error.](https://github.com/synthetos/TinyG/wiki/SpDir-Continues-To-Flash-Error)

This problem was solved using unlocking bits using ATmel-ice programmer as stated in the link.

Link: [Read more about tinyG](https://github.com/synthetos/TinyG/wiki)

### 2. Controller box

For storing the tinyG board, a controller box is developed.
Version 1: 3D printed controller box is developed .

<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/e4716715-8abe-4f5e-9f4d-ae529ddad9f2" width="400">

Version 2 : Laser cut box is used to house the board and limit switch also.

<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/4a70cba8-2daa-4211-bd0c-699a2be16d56" width="400">


### 3. Nema17 motors and parameters

The stepper motors that we have used are 17PM-K374BN01CN model, bipolar type joined with the driver of TinyG board.

The specifications of motors are shown below:   

<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/867addc2-fad8-4400-9b60-76b62f637b5d" width="400">

### 4. Solenoid Linear actuator

For embossing the dots for braille script, solenoid actuator is used. 12V is needed to activate the solenoid which is controlled by signal.

<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/19dd8b27-4da9-426f-a75a-bb9403ed558d" width="400">


### 5. Relay switch

Fan output from the TinyG is constant voltage output and has no control using the board. Hence, relay switch is used to provide voltage to solenoid and control the signal also.

<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/de9dd7fa-9313-46fb-92a7-e9941beeb730" width="400">

### 6. Limit switch

For homing the motors , limit switch are used at the end of axis terminal. Limit switch definition is an electromechanical switch that operates by any physical force or the movement of a machine. These switches are very helpful in detecting the absence or presence of an object, counting, detecting speed, detecting movement range, travel limit, positioning, etc. These switches include three terminals NO (Normally Open), NC (Normally Open) & Common.

<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/814cbc4d-5073-4adf-96d1-8663b859a377" width="400">
