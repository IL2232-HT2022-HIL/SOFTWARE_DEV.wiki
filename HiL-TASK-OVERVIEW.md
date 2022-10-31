

In this page, the fundamental functionality of the RTOS tasks is described that is required in this project. They all follow the same structure and should be modular enough to plug in and out as common programming functions.


# 📖 Summary of tasks

**The following tasks exists as of today:** 


|  `Task Name`                      | **Task Function**        |
|-----------------------------------|--------------------------|        
| `HiL_task_server_gateway`         | Ethernet Management      |  
| `HiL_task_server_controller`      | Message Management       |  
| `HiL_task_SHT20_emulator`         | SHT20 Sensor Emulation   |
| `HiL_task_Potentiometer_emulator` | Potentiometer Emulation  |
| `HiL_task_74HC595D_emulator`      | Shift Register Emulation |


**Tasks that may be included in the future are the following:**

`HiL_task_display` <br>
This task servers the purpose of emulating the screen. Because the nature of the student lab, it is challenging to test the display feature to a greater extent. Validation of received SPI data can be implemented. However, seeing what is actually is displayed on the screen is a harder task that is out-of-scope for this project. 

`HiL_task_CAN` <br>
On the MCU Shield, a CAN interface exists that could be used in the student lab in the future. <br> Working on a CAN task for communication validation can therefore be a nice addition to the project. At the moment, this task is unspecified. 

`HiL_task_LIS2DW12_emulator` <br>
An accelerometer is placed on the shield that communicates over I2C with the MCU. Emulation of the accelerometer is possible.
This task is a "nice to have", and may be implemented if time allows it. 



# 🛰️ Communication Between Tasks


`TO BE FILLED IN`




# 🔍 Detailed Task Description 

## `HiL_task_server_gateway` (Ethernet Management)

## `HiL_task_server_controller` (Message Management) 

## `HiL_SHT20_emulator` (Temperature & Humidity Emulation)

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


**REQUIREMENTS**



**SPECIFIED INPUTS**

**SPECIFIED OUTPUTS**

*ADDITIONAL COMMENTS** 




## `HiL_74HC595D_emulator` (Shift Register Emulation)
DESCRIPTION:
We need to emulate the shift register on the adapter board.

It needs to read certain pins in order to functions as designed by hardware. 

INPUTS: 
None 

OUTPUTS: 
None 














