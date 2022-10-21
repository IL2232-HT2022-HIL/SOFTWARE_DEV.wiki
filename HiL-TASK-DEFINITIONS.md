
# 🔖 HIL TASK DEFINITIONS


In this page, we explain the fundamental functionality of the RTOS tasks that we need to include in this project. They all follow the same structure and should be modular enough to plug in and out as common programming functions. 


## 💀 SKELETON:

## Temp & Humidity 

Description:
We need to emulate the temperature and humidity of the physical sensor.
This is done over I2C protocol, and therefore we need to read up on how this data is generated and sent. 
It is expected that this sensor does not receive any messages, and instead just send data. 

This task can be suspended when not in use. 

INPUTS: 
* Desired temperature
* Desired humidity 

OUTPUTS: 
Unclear at this point. 

## Accelerometer (Nice to have) 


## Shift Register
DESCRIPTION:
We need to emulate the shift register on the adapter board.

It needs to read certain pins in order to functions as designed by hardware. 

INPUTS: 
None 

OUTPUTS: 
None 




# ❗ FUNCTION DEFINITIONS

## 💀 SKELETON:

DESCRIPTION:
* What the functionality is 
* what hardware does this function use? 

INPUT:
What do we believe the inputs of this function should be? 

RETURN VALUE: 
How does the output look like (return value, semaphore use, etc.) 


## FUNCTIONS 

### Binary Push function
DESCRIPTION: 
Any button or switch can use this function to change its state. 
In the IOC file, the buttons and switches are assigned to GPIO output pins in different modes (PUSH PULL or OPEN DRAIN).

INPUT: 
What button or switch we want to change, only name provided with desired state. 

RETURN VALUE: 
None, this is a directional function. 


### Binary read function
DESCRIPTION: 


INPUT: 

RETURN VALUE: 




