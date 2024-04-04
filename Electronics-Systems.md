
The main controller is TinyG along with other accessories. The basic electronic components are: 

### 1. TinyG v8 board

The TinyG project is a multi-axis motion control system. It is designed for CNC applications and other applications that require highly precise motion control. TinyG is meant to be a complete embedded solution for small/medium motor control. 

![IMG_20231219_122103](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/140875358/e2b8dbd6-7227-4506-8693-3de63a77864b)

Link: [Read more about tinyG](https://github.com/synthetos/TinyG/wiki)

### 2. Controller box

For storing the tinyG board, a controller box is developed.
Version 1: 3D printed controller box is developed .

![Picture6](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/38334085-9f95-410a-8f42-87c653699833)
![Picture5](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/601ddc11-ccdd-413e-b9a4-0efd9824da6c)




### 3. Nema17 motors and parameters

The stepper motors that we have used are 17PM-K374BN01CN model, bipolar type joined with the driver of TinyG board.

![viber_image_2024-04-03_12-56-43-995](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/140875358/d90e1a80-e6d4-476e-b084-12f240e180e0)

The specifications of motors are shown below:   

![Picture11](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/867addc2-fad8-4400-9b60-76b62f637b5d)

### 4. Solenoid Linear actuator

For embossing the dots for braille script, solenoid actuator is used. 12V is needed to activate the solenoid which is controlled by signal.

![Picture1](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/19dd8b27-4da9-426f-a75a-bb9403ed558d)


### 5. Relay switch

Fan output from the TinyG is constant voltage output and has no control using the board. Hence, relay switch is used to provide voltage to solenoid and control the signal also.

![Picture14](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/de9dd7fa-9313-46fb-92a7-e9941beeb730)

### 6. Limit switch

For homing the motors , limit switch are used at the end of axis terminal.

![Picture16](https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/814cbc4d-5073-4adf-96d1-8663b859a377)
