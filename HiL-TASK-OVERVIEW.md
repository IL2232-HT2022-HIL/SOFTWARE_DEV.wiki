

In this page, the fundamental functionality of the RTOS tasks is described that is required in this project. They all follow the same structure and should be modular enough to plug in and out as common programming functions. Keep in mind that task names are limited to 15 characters in STM32CubeIDE.


# 📖 Summary of tasks

**The following tasks exists as of today:** 


|  `Task Name`                      | **Task Function**        |
|-----------------------------------|--------------------------|        
| `Task_gateway`                    | Server Management        |  
| `Task_controller`                 | Message Management       |  
| `Task_SHT20`                      | SHT20 Sensor Emulation   |
| `Task_74HC595D`                   | Shift Register Emulation |


**Tasks that may be included in the future are the following:**

`Task_display` <br>
This task servers the purpose of emulating the screen. Because the nature of the student lab, it is challenging to test the display feature to a greater extent. Validation of received SPI data can be implemented. However, seeing what is actually is displayed on the screen is a harder task that is out-of-scope for this project. 

`Task_CAN` <br>
On the MCU Shield, a CAN interface exists that could be used in the student lab in the future. <br> Working on a CAN task for communication validation can therefore be a nice addition to the project. At the moment, this task is unspecified. 

`Task_LIS2DW12` <br>
An accelerometer is placed on the shield that communicates over I2C with the MCU. Emulation of the accelerometer is possible.
This task is a "nice to have", and may be implemented if time allows it. 



# 🛰️ Communication Between Tasks


`TO BE FILLED IN`




# 🔍 Detailed Task Description 

<details> <summary>


## `Task_gateway` (Server Management)


</summary>



**TASK PARAMETERS** <br>
Task Period: <br>



**DESCRIPTION** <br>
In order to stimulate the HiL-board outputs and receive data from the board, a communication link between a Python client and the HiL-board is established over UART that is handled by the onboard ST-link. This task make sure that data is read from the UART peripheral and stored in a buffer for later use by the `HiL_task_server_controller` in order to command the HiL-board. In addition to receiving data and storing it for later use, the task should also be able to send commands back to the python client over the same UART communication link. 

**INPUTS** <br>
8-bit UART via the ST-link TO the HiL-board

**OUTPUTS** <br>
8-bit UART via the ST-link FROM the HiL-board




</details>


<details> <summary>

## `Task_controller` (Message Management) 

</summary>

</details> 



<details> <summary>

## `Task_SHT20` (Temperature & Humidity Emulation)

</summary>


**DESCRIPTION** <br>
We need to emulate the temperature and humidity of the physical sensor.
This is done over I2C protocol, and therefore we need to read up on how this data is generated and sent. 
It is expected that this sensor does not receive any messages, and instead just send data. 

**INPUTS** <br>
* Desired temperature
* Desired humidity 

OUTPUTS: 
Unclear at this point. 

</details> 



<details> <summary>

## `Task_74HC595D` (Shift Register Emulation)

</summary>


DESCRIPTION:
We need to emulate the shift register on the adapter board.

It needs to read certain pins in order to functions as designed by hardware. 

INPUTS: 
None 

OUTPUTS: 
None 



</details> 











