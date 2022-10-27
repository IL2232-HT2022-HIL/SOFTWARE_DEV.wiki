# 🧱 HiL MCU Code Structure 


## INTRODUCTION

In order to get a modular way of working with code in CUBE IDE, it has been decided that a given code organisation should take place.
As of now, there exists several source files with the majority of the self written code found in them:

* `HiL_config.h`
* `HiL_controller (.c/.h)`
* `HiL_gateway (.c/.h)`
* `Hil_mcu_commands (.c/.h)`

The reasoning behind splitting up the code is to modularise the program as much as possible, as requested by the project description. Depending on the circumstances, it should be possible to only be required to swap out one of the files for an adapted version to get the HiL software to run on another STM32 platform. We can, for example, either use usb or ethernet in the future, and the only change that would be required is what code is executed. 


## Input message structure from Python Client

The input to the HiL-board from the python client is an array of integers. The size of the integers is by default 3 integers long, and can be extended for certain python client commands. The message found in the array has three main parts: the _REQUEST_, the _OBJECT_ and the _ACTION_ part. The REQUEST tells the HiL-board what kind of action should be taken, the _OBJECT_ part tells the board what specific object should be affected and the _ACTION_ specifies the exact action that should be taken.

What the values of the _REQUEST_, _OBJECT_ and _ACTION_ is in turn encoded in the HiL_config.h file. 

Since C does not natively support data structures such as dictionaries or strings, _REQUEST_, _OBJECT_ and _ACTION_ are encoded as defines with a corresponding integer. These defines can be found in the _HiL_config.h_ file. The idea is that it is desired to handle the parsing as if we dealt with strings, but we represent every keyword by an integer instead. 

The general **input** structure is the following: <br />
`input_array = [REQUEST, OBJECT, ACTION]`

Example: if a user would want to turn on a led, the message could be:<br />
`actuate_SW5_ON`

with the encoding, it could be translated into: <br />
`[0,5,1]`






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



