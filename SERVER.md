# 🧱 HiL MCU Code Structure 


## INTRODUCTION

In order for the firmware to be compatible with the self-developed [communication standard](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/CLIENT-SERVER-COMMUNICATION), a dedicated server task is included in the firmware. The core idea of this task
is to handle the incoming messages sent from the client, and respond back with appropriate
response frames. The task is synchronously receiving its data from the USB message queue with the received
messages from the client. A design aspect that was taken into consideration was the portability
of this task. In the future, it is not certain that the Nucleo-F767ZI platform is going to
be the dedicated HiL-server. Additionally, other communication protocols could be used to
communicate to, and from, the HiL-server. To enable the ability of great modification, several
source files located in the [HiL_code repository](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/tree/main/Board-code/HiL_Board/HiL_code)
are introduced:

* `HiL_config.h`
* `HiL_controller (.c/.h)`
* `HiL_gateway (.c/.h)`
* `Hil_mcu_commands (.c/.h)`


As described in [CLIENT SERVER COMMUNICATION](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/CLIENT-SERVER-COMMUNICATION) , the [HiL_config.h](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Board-code/HiL_Board/HiL_code/Inc/HiL_config.h) contains the agreed-upon supported objects and how each message should be decoded. 
This data comes into play in the [HiL_controller](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Board-code/HiL_Board/HiL_code/Src/HiL_controller.c) file. The purpose of this file is to decode the messages 
that have previously been encoded into integers by the client. For `Request`, `Object` and object group keywords, 
the parsing of the messages is done through switch cases. The cases consist of the defined keywords from the 
configuration file and make the server either handle a particular sequence of bytes or respond back the client
that a particular requested action is not supported. The Pseudo code of the structure can be seen
below:

```C
switch(recieved_data[CONTROLLER_REQUEST])
{
    case valid_request_1: 

        some action.. 
        break;

    case valid_request_2:

        some other action.. 
        break; 
        
    default:
        should not get here, report error. 
}

```

The controller function can later call specific functions found the the [HiL_mcu_commands](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Board-code/HiL_Board/HiL_code/Src/HiL_mcu_commands.c)
file that host the functionality to interact with peripherals, such as buttons, DAC or timers. While
the controller file would work on any mcu, the HiL mcu commands file could be platform
specific. The [HiL_gateway](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Board-code/HiL_Board/HiL_code/Src/HiL_gateway.c) file host the functionality of how the message that is going to be
transmitted by the server will be carried out. If the communication protocol would change in
the future, the function used for USB could simply be replaced with something else in order to
facilitate the new need.

The reasoning behind splitting up the code is to modularise the program as much as possible, as requested by the project description. Depending on the circumstances, it should be possible to only be required to swap out one of the files for an adapted version to get the HiL software to run on another STM32 platform. We can, for example, either use usb or ethernet in the future, and the only change that would be required is what code is executed. 

## File Breakdown

### HiL_config.h
This file serves as the "go to" file for configuring the HiL_board setup. The idea is that if any parameter needs to change over the course of the project, it will be done in this file. 

### HiL_controller (.c/.h)
`All functions coming from this file start their name with: HiL_controller`

The HiL_controller file make sure that user request generated from the python client is handled properly. It parses the message, error check it to some extent att call the functions needed to execute the requested action. 

### HiL_gateway (.c/.h)
`All functions coming from this file start their name with: HiL_gateway`

This file handles the communication with the python client. It contains the necessary functions in order to pack and unpack messages that are sent to and from the board.  

### HiL_mcu_commands (.c/.h)
`All functions coming from this file start their name with: HiL_mcu_commands`

This file contain all mcu specific code controlling the peripherals, or reading the peripheral values. 





<!---

# **TABLE OF CONTENTS**
* Why tasks?
* Creation
* Scheduling
* Coding


***


## Why tasks?
This project uses a Real Time Operating System (RTOS) called freeRTOS. A RTOS basically consists of a kernel and tasks. The kernel is the RTOS itself that handles scheduling and running of tasks as well as communication between them. So in order for us to run code using the operating system we need said code to be in tasks. Each task should have clear purpose and goal. Think of a task as a program or app on your personal computer.

## Creation
To create a task we need to use STM32CubeIDE. 
1. With STM32CubeIDE, open the board configuration file (.ioc).
2. In the leftmost column, press middleware: 
![image](https://user-images.githubusercontent.com/113603523/194315819-46583d57-5928-4849-a549-b43da7b4d239.png)
3. From that dropdown, press freeRTOS:
![image](https://user-images.githubusercontent.com/113603523/194316030-caa406e0-0b93-4593-948e-bd3097dfdd2b.png)
4. Press the "Tasks and queues" tab:
![image](https://user-images.githubusercontent.com/113603523/194316430-ebd1b236-0b96-4e6f-94a2-60db80cc5b0a.png)
5. Press the "add"-button under the tasks-section.
5. Set a good, descriptive task name e.g.: "blinkyTask". Also set a good name for the entry function for the task which is used to contain the code for the task and start the task. E.g.: "StartBlinkyTask".
6. Set the priority or leave it be and then press ok.
7. Make sure to save the board configuration file and press ok when asked to generate code when saving. Then your changes will be reflected in main.c .

**GREAT!** Now your task has been created in the RTOS and will be run.

## Scheduling
The RTOS handles scheduling according to the priorities given to each and every task. However in our initial testing of tasks we found that giving tasks different priorites made them behave irrationally and unintuitive. So if you are to change priorities, do it with caution and care.

## Coding
_After_ you've created your task it's time to write it! The code that the task is going to run in real time is located in main.c. We suggest that the actual task is written in a seperate file to keep main.c more comprehensible. Since main.c is rather lenghty, use ctrl+F/cmd+F to find the task entry:
![image](https://user-images.githubusercontent.com/113603523/194332775-ebcb49d2-d4fd-4af4-8009-1c09fa602cbd.png)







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
8-bit USB TO the HiL-board

**OUTPUTS** <br>
8-bit USB FROM the HiL-board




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

-->


