# 🧱 HiL MCU Code Structure 


## INTRODUCTION

In order to get a modular way of working with code in CUBE IDE, it has been decided that a given code organisation should take place.
As of now, there exists several source files with the majority of the self written code found in them:

* `HiL_config.h`
* `HiL_controller (.c/.h)`
* `HiL_gateway (.c/.h)`
* `Hil_mcu_commands (.c/.h)`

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





