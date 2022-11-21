# 📖 Overview

In order to make the communication scalable in the future, the communication strategy is kept simple. It is expected that additional complexity can be implemented in the server client if needed. 

## 🛰️ Message structure between client and server

This project heavily relies that code is written in both Python and C. It is therefore sought after to establish a communication strategy that is both easy to handle in respective programming languages. Since C does not natively support data structures such as dictionaries or strings, 
the communication will be in a form that is by default supported by both C and Python. It should also be easy to encode messages into something that can be transmitted over ETHERNET or UART, and at the same time also be analyse-able with measurement tools, such as oscilloscopes. Because of this, integer arrays became the chosen structure for the communication. 

In order to make the communication easily readable for humans, without having to send strings over the communication link, a set of defines found in the _HiL_config.h_ file on the HiL-server side and the [_HiL_config.py_](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_config.py) file on the HiL_client side are established to encode numbers into actual keywords. The idea is that it is desired to handle the parsing of the message in C as if we dealt with strings, but we represent every keyword by an integer instead without losing any readability. From a user perspective, the parsing will look no different compared to using dictionaries since the defined values are replaced in compile time. The only crucial part is that all messages agree with the defined communication strategy found on this page, and that the client side and server side have the same integer selected for every keyword. This can easily be established if a script is developed that auto-generates the __HiL_config.h__ file based on the [_HiL_config.py_](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_config.py) file. This feature does not exists today, so the developer will have to make sure the config files matches manually.  

The size of a transmitted integer array is as of today 2-4 integers long. What is common for every Client transmission is that the message is composed of three main parts:

`The request:` <br>
Specifies what kind of action should be taken. It could either be that a certain switch should be actuated or that certain information is wanted from the board. 

`The object:` <br>
Specifies the actual peripheral or other object that the requested interaction comes from. This could be the selection of a specific switch, or a specific emulated sensor that should change its output value. 

`The action:` <br>
This keyword specifies the actual action that is requested. It could be the requested state of the selected switch or contain the specified value that an emulated sensor should output. Depending on the selected object, the action can be sent as 2 integers to handle situations where 16-bit values are required, for example when a 12-bit DAC value has to be specified. 


Independent of the message, the first index of the array will be sent first. In the case for a client transmission to change a peripheral state, the general input structure would be something like the following: <br />
`input_array = [REQUEST, OBJECT, ACTION1, ACTION2*]`



**To give a dummy example, that is not related to the actual code, something like this could be sent:**

If a user would want to turn on a led, the message composed by keywords found in the __HiL_config.h_ files could be:<br />
`actuate_SW5_ON` <br>
with the encoding, it could be translated into: <br>
`[0,5,1]` <br>
and sent as: <br>
`0 -> 5 -> 1`

# 💬 Message Transactions

The Client is in full control of the messages sent back and forth between the client and server (HiL_board). Every transaction start with a request from the client, IE the computer python client with robot framework as the request source. 

The general strategy for the messages are as following: <br>
* One message only control one feature of the HiL_board (not multiple buttons at the time for example). If a user want to engage several buttons at once, this feature has to be abstracted in the python client code.
* Every message to the HiL_board result in a reply (with request information or status of request).
* If no reply received, something went wrong and the test is failed.
* Every keyword or value is 1 Byte in size

## 🔖 Message Transaction Definitions

### **`Normal HiL_board peripheral value change`**

**DESCRIPTION** <br>
This message type is used when a value of a peripheral that the HiL_board controls is going to be changed.
This can be things like button states, emulated sensor values or initiation of certain functions. 

**TRANSMITTED MESSAGE STRUCURE** <br>
`To_be_transmitted = [ CONTROLLER_REQUEST, CONTROLLER_OBJECT, CONTROLLER_ACTION1, CONTROLLER_ACTION2* ]` <br>
_* CONTROLLER_ACTION2 might be omitted depending on type of object the message handles._

Supported `CONTROLLER_REQUEST` keywords: <br>
`CONTROLLER_REQUEST_GET`     -> Gets wanted information information from the board. <br>
`CONTROLLER_REQUEST_ACTUATE` -> Control of binary peripherals. <br>

**RECIEVED MESSAGE STRUCTURE** <br>
`To_be_recieved = [ VALUE1, VALUE2* ]` <br>
_* VALUE2 might be omitted depending on type of object the message handles._ <br>
In case VALUE2 is used, it will be combined with VALUE1 to form a 16-bit number. In this case, VALUE1 is the lower part of the 16-bit number. In other words: 
> Combined_16_bit_value = (VALUE2 << 8) + VALUE1


### **`Normal HiL_board peripheral value receive request`**

**DESCRIPTION** <br>
This message type is used when a value of a peripheral that the HiL_board controls is going to be read back to the client.
This can be things like button states or outputs from the MCU board that is required to assure a specific test can be verified. 

**TRANSMITTED MESSAGE STRUCURE** <br>
`To_be_transmitted = [ CONTROLLER_REQUEST, CONTROLLER_GET_GROUP, CONTROLLER_GET_OBJECT]` <br>
note: CONTROLLER_REQUEST = CONTROLLER_GET.

Supported `CONTROLLER_GET_GROUP` keywords:<br>
`CONTROLLER_GET_GROUP_BINARY` -> Gets wanted information information from the board. <br>


**RECIEVED MESSAGE STRUCTURE** <br>
`To_be_recieved = [ VALUE1, VALUE2* ]` <br>
_* VALUE2 might be omitted depending on type of object the message handles._ <br>
In case VALUE2 is used, it will be combined with VALUE1 to form a 16-bit number. In this case, VALUE1 is the lower part of the 16-bit number. In other words: 
> Combined_16_bit_value = (VALUE2 << 8) + VALUE1






## ❔ Examples of Transaction flow 


TO BE FILLED :)




# 🗒️  Summary of supported communication as of today: 

| **Message Type**         | **Structure**                                                                      |
|--------------------------|------------------------------------------------------------------------------------|
| HiL_server reply         | [VALUE1, VALUE2*]                                                                  |
| peripheral value change  | [ CONTROLLER_REQUEST, CONTROLLER_OBJECT, CONTROLLER_ACTION1, CONTROLLER_ACTION2* ] |
| peripheral value request | [ CONTROLLER_REQUEST, CONTROLLER_GET_GROUP, CONTROLLER_GET_OBJECT]                 | 


# 🔑  Table of supported keywords:

| **Keyword** (`structure keyword`, **content keyword**)| **Defined Value**   | **Description**    |
|-------------------------------------------------------|---------------------|--------------------|
| `CONTROLLER_REQUEST`                                  |                     |                    |
| CONTROLLER_REQUEST_GET                                | 0                   |                    |
| CONTROLLER_REQUEST_ACTUATE                            | 1                   |                    |
| CONTROLLER_REQUEST_POTENTIOMETER                      | 2                   |                    |
| CONTROLLER_REQUEST_SHT20                              | 3                   |                    |
|                                                       |                     |                    |
| `CONTROLLER_OBJECTS`                                  |                     |                    |
| `BINARY_OBJECTS`                                      |                     |                    |
| SW5                                                   | 0                   |                    |
| SW6                                                   | 1                   |                    |
| SW7                                                   | 2                   |                    |
| SW8                                                   | 3                   |                    |
| button3_A                                             | 4                   |                    |
| button3_B                                             | 5                   |                    |
| button3_C                                             | 6                   |                    |
| button3_D                                             | 7                   |                    |
| button3_center                                        | 8                   |                    |
| TL1_Car                                               | 9                   |                    |
| TL2_Car                                               | 10                  |                    |
| TL3_Car                                               | 11                  |                    |
| TL4_Car                                               | 12                  |                    |
| `SHT20_OBJECTS`                                       |                     |                    |
| TEMP_SENSOR                                           | 0                   |                    |
| HUMI_SENSOR                                           | 1                   |                    |
| `POT_OBJECTS`                                         |                     |                    |
| Poti                                                  | 0                   |                    |
|                                                       |                     |                    |
| `CONTROLLER_ACTION1`                                  |                     |                    |
| OFF                                                   | 0                   |                    |
| ON                                                    | 1                   |                    |
| `CONTROLLER_ACTION2`                                  |                     |                    |
| OFF                                                   | 0                   |                    |
| ON                                                    | 1                   |                    |


