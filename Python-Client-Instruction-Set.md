
## General rules:
* Every action in HiL-board is one ethernet packet. 
* Robot framework calls method in the "Library class", this class can be used to call other non-robot framework functions or classes. 
* If robot framework instruction needs to split up into several ethernet instructions, this is done in python. 

## Binary State Actuators (buttons, switches):
* switches and button treated the same, ie they can be on or off
* we might do some pre-processing of robot framework lines in python. 

## Instruction set
* Set switch/button number 0-12 to on/off

    actuate_SW(0-12)_(ON|OFF)

* Set potentiometer value

    actuate_POT_(value)

* Set temperature and humidity sensor value

    actuate_TEMP-HYM_(temp-value)-(hym-value)

* Set accelerometer value

    actuate_ACC_(value)


















