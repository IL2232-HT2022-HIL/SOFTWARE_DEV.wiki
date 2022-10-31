
# 🔖 HIL TASK DEFINITIONS


In this page, the fundamental functionality of the RTOS tasks is described that is required in this project. They all follow the same structure and should be modular enough to plug in and out as common programming functions.


## Summary of tasks

**The following tasks exists as of today:** 


|  **Task Name**                    | **Task Function**        |
|-----------------------------------|--------------------------|        
| `HiL_task_server_gateway`         | Ethernet Management      |  
| `HiL_task_server_controller`      | Message Management       |  
| `HiL_task_SHT20_emulator`         | SHT20 Sensor Emulation   |
| `HiL_task_Potentiometer_emulator` | Potentiometer Emulation  |
| `HiL_task_74HC595D_emulator`      | Shift Register Emulation |
| `



## Communication Between Tasks


## Detailed Task Description 




### `HiL_command_handler`


### `HiL_SHT20_emulator`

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

### `Accelerometer (Nice to have)` 


### `HiL_74HC595D_emulator` (Shift register)
DESCRIPTION:
We need to emulate the shift register on the adapter board.

It needs to read certain pins in order to functions as designed by hardware. 

INPUTS: 
None 

OUTPUTS: 
None 

### `HiL_Potentiometer_emulator`








## ❗ FUNCTION DEFINITIONS

## 💀 SKELETON:

DESCRIPTION:
* What the functionality is 
* what hardware does this function use? 

INPUT:
What do we believe the inputs of this function should be? 

RETURN VALUE: 
How does the output look like (return value, semaphore use, etc.) 

## Binary Push function
DESCRIPTION: 
* Any button or switch can use this function to change its state. 
* Allowed states are ON and OFF. 
* In the IOC file, the buttons and switches are assigned to GPIO output pins in different modes (PUSH PULL or OPEN DRAIN).
INPUT: 
1. What button or switch that we need to actuate.
2.  What state we desire for this button or switch

RETURN VALUE: 

integer


if 1, everything is ok, 
if 2, the command failed to execute (name not found) 


## Binary read function
DESCRIPTION: 
* We want to retrieve the state of a led or other readable input.
* The values read are digital (either 1 or 0). 
* The function tries to fulfil the request of getting the binary value. 

INPUT: 
* What input we want to read (signal name)

RETURN VALUE: 
* integer. If value is -1, we were not able to read the signal. 




