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



