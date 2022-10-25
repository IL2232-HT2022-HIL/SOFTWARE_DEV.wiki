
## General rules:
* Every action in HiL-board is one ethernet packet. 
* Robot framework calls method in the "Library class", this class can be used to call other non-robot framework functions or classes. 
* If robot framework instruction needs to split up into several ethernet instructions, this is done in python. 

## Binary State Actuators (buttons, switches):
* switches and button treated the same, ie they can be on or off
* we might do some pre-processing of robot framework lines in python. 

## Value Based Actuators (potentiometer, temperature, humidity, accelerometer)
* will each have an individual value range
* not instant change, a time to change included

## Instruction Set
* Set switch/button number 0-12 to on/off

    actuate_SW(0-12)_(ON|OFF)

* Set potentiometer value

    actuate_POT_(value)_(time)

* Set temperature and humidity sensor value

    actuate_TEMP_(value)_(time)
    actuate_HYM_(value)_(time)

#### Maybe
* Set accelerometer value

    actuate_ACC_(value)_(time)


















