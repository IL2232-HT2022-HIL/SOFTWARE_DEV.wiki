
## General rules:
* Every action in HiL-board is one ethernet packet. 
* Robot framework calls method in the "Library class", this class can be used to call other non-robot framework functions or classes. 
* If robot framework instruction needs to split up into several ethernet instructions, this is done in python. 

## Binary State Actuators (buttons, switches):
* switches and button treated the same, ie they can be on or off
* we might do some pre-processing of robot framework lines in python. 

actuate_SW(1-4)_(ON|OFF)
















