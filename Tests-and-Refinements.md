### Wire and test all accessories

Test motors before wiring, never connect or disconnect anything (except possibly USB) with the power on. After testing motors, all motors are tested in a configuration with a solenoid actuator, limit switch and relay switch. All the components are configured/controlled individually using the tinyG controller. 
Motor->done
Solenoid->Done


### Tests and Refinements

The test version setup is developed using the old 3D printer.

https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/86a4eda6-1303-4c5d-b6ea-f5c6781279ad


Following tests and improvements are done using the test setups : 

Test 1 :
<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/48b17c3a-c436-4bc5-957c-5a5351915bbe" width="400">


Problem Observed | Rectification
-- | --
Correct Dimension of braille is needed. | New size and dots spacing are opted
Motor Vibration | Stepper motor parameter is adjusted.

Test 2:

<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/f34b2b74-f5a1-465b-8657-e459b3071d19" width="400">

Problem Observed | Rectification
-- | --
Non uniform Embossing	| Modify the bed orientation
Motor Heating	| Current rating is adjusted


Test 3:

<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/63741c33-481b-4ad5-a3d8-fb3e28f162f9" width="400">


Problem Observed | Rectification
-- | --
Less penetration	| Proper thickness of paper is used.


Test 4 :

<img src="https://github.com/fablabnepal1/Desktop-Braille-Printing-Machine/assets/152140777/92802cd8-1bcf-4fd5-8cc1-76e17ba1ef68" width="400">

Problem Observed | Rectification
-- | --
Vertically mirrored letter | The solenoid should engrave from upside down , so next version is developed.
