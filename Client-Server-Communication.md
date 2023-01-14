# 📖 Overview

This section explains how the communication between the Client and the Server is designed in order to translate a test script written in the Robot Framework file format to data streams that can be sent over a data link, such as Ethernet or USB. First, the fundamental principle of the message strategy is explained.

## 🛰️ Message structure between client and server

This project heavily relies that code is written in both the programming languages Python and C. It is therefore sought after to establish a communication strategy that is both easy to handle in respective programming languages. Since C does not natively support data structures such as dictionaries or strings, the communication is in a form that is by default supported by both C and Python. It should also be trivial to encode messages into a form that can be transmitted over ETHERNET or UART, and at the same time also be analyse-able with measurement tools, such as oscilloscopes. Because of this, integer arrays became the chosen structure for the communication. If all aspects were combined, it became evident that a "Two language breakdown" communication strategy was required to solve the task. It is of high priority that it should be possible to maintain a high level of readably and intuitiveness of the test script that the user of the HiL-system writes. The reason for this is that the HiL-system replaces the work that a human would do at a testing event. In one of such events, the tester would get a set of instructions to execute in order to validate the function of the design under test. It is therefore undesired that the tester should need to write lines of test commands with abstract language use or abbreviations for words instead of writing real sentences. 

In order to realise this desire, it was decided to divide up every line of test code into **two stages**: <br>
First, every line of code is treated as one _instruction_. The _instruction_ should be the equivalent of a lab instruction that a person could have received in order to test the functionality of a product. After the instruction is read by the python client, that is interfacing with the test-script, it is translated into several _messages_. While instructions might not be trivial to directly translate into an array of integers that is sent from the client, the messages are aimed to be easier to translate to lower abstraction forms. The _messages_ are still readable, but only to the point where debugging of the code is achievable.

To best explain the difference between an _instruction_ and _messages_, an example of pushing a button is shown: 

The instruction:
```
push SW5 for 1 second
```
Becomes the following messages:
```
ACTUATE SW5 ON
..followed by 1 second of delay generated in the client..
ACTUATE SW5 OFF
```
In order to make the communication easily readable for humans, without having to send strings over the communication link, a set of defines found in the _HiL_config.h_ file on the HiL-server side and the [`HiL_config.py`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_config.py) file on the HiL_client side are established to encode keywords into numbers. The idea is that it is desired to handle the parsing of the message in C as if we dealt with strings, but we represent every keyword by an integer instead without losing any readability. From a user perspective, the parsing will look no different compared to using dictionaries since the defined values are replaced in compile time. The only crucial part of the encoding and decoding process is that all messages agree with the defined communication strategy found on this page, and that the client side and server side have the same integer selected for every keyword. This can easily be established if a script is developed that auto-generates the `HiL_config.h` file based on the [`HiL_config.py`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_config.py) file. This feature does not exists today, so the developer will have to make sure the config files matches manually.  

The instructions are broken down into messages that can be transmitted with three to four integers. What is common for every Client message is that the transmission is composed of **three main parts**:

`The request:` (1 Byte) <br>
The request specifies what kind of message that is sent. It could for example specify that we want to change one of the button states, change an emulated sensor value or demand specific data from the Server. 

`The object:` (1 Byte) <br>
While the request specifies the type of message, the object keyword specifies more precisely what state is going to be changed. For example, if the request specified that a button will change state, the object would specify which button should be changed. In the case where the request would be to change a particular emulated sensor value coming from a task with multiple states, like the SHT20 sensor emulator, the object would specify which of the emulated values that should change. 

`The action:` (1-2 Bytes) <br>
Now when both the type of message, and the specific object that is being change has been identified, it is now time to specify the new state that is requested from the client. The action keywords contain the actual requested state that will be enforced on a specific peripheral or emulated state. If a switch is going to be switched on, the action keyword would specify this. Depending on the selected object, the action can be sent as 2 integers to handle situations where 16-bit values are required, for example when a 12-bit DAC value has to be specified.


Independent of the type of message, the first index of the array will be sent first. In the case for a client transmission to change a peripheral state, the general input structure would be something like the following: <br />
`input_array = [REQUEST, OBJECT, ACTION1, ACTION2*]`

**To give a dummy example, something like this could be sent:**

If a user would want to turn on a led, the message composed by keywords found in the __HiL_config.h_ files could be:<br />
`ACTUATE SW5 ON` <br>
with the encoding, it could be translated into: <br>
`[0,0,1]` <br>
and sent as: <br>
`0 -> 0 -> 1`

If the two examples given in this part are combined, the whole structure of the HiL-Client can be displayed. <br>
Let's assume that it is desired to turn on switch SW5 for one second. This is what would happen in the HiL-Client: 

**The overall structure** <br>
`Instruction` -> `Messages` -> `Arrays`

**Step-by-step** <br>

`Instruction` <br>

```
push SW5 for 1 second
```

`Messages` <br>

```
ACTUATE SW5 ON
..followed by 1 second of delay generated in the client..
ACTUATE SW5 OFF
```

`Arrays` <br>
```
[1,0,1,0]
..1 second delay..
[1,0,0,0]
```

# 💬 Message Transactions

The communication scheme consists of a classic Client-Server interaction, where the Python script is the Client side and the HiL_board is the server side. The Client is in full control of the messages sent back and forth between the client and server. Every transaction start with an asynchronous request from the client. In order to validate every message that is sent from the Python Client, the server is expected to respond with a status message. For example, if the client would send a message to turn on a particular switch, the server would try to decode the message, perform the request and return a command indicating if the message was successfully sent. However, if the server is not able to complete the request from the client, an error code can be sent back, which will be handled inside the client with pre-defined meaning of every error code. The Python Client could for example receive an error code indicating that the switch the user tries to actuate is in fact non-existent. This could for example happen if the code developer updates the python client with new switch functionality, but forgets to update the code on the board side. Another possible cause could be that the code developer is using a configure file that is meant to be used for another HiL-platform. The message transactions are designed in such way that debugging the code should be easy and be assisting the user of what might have gone wrong. 

The general strategy for the messages are as following: <br>
* One message only control one feature of the HiL_board (not multiple buttons at the time for example). If a user want to engage several buttons at once, this feature has to be abstracted in the python client code.
* Every message to the HiL_board result in a reply (with request information or status of request).
* If no reply received, something went wrong and the test is failed.
* Every keyword or value is 1 Byte in size.

## 🔖 Message Transaction Definitions

In this section, the different frameworks for the transactions that may take place are described and shown. As of today, there exists three distinct frames that can be used for the transaction: the `value change`, the `value receive` and the `reply` frames. The transaction is defined as a message sent from the Python Client together with the corresponding reply to that message that is sent back from the Server hardware. The message sent from the Python Client in the beginning of every transaction is either a `value change` frame or a `value receive` frame. As of today, the reply will always have the same appearance, independently of the first transmitted frame. However, if the need of larger data frames to be sent as a reply to a request, this framework can change to accommodate that need. 


***

### **`value change`**

**DESCRIPTION** <br>
This message type is used when a value of a peripheral that the HiL_board controls is going to be changed.
This can be things like button states, emulated sensor values or initiation of certain functions. 

**TRANSMITTED MESSAGE STRUCURE** <br>
`To_be_transmitted = [ CONTROLLER_REQUEST, CONTROLLER_OBJECT, CONTROLLER_ACTION1, CONTROLLER_ACTION2* ]` <br>
_* CONTROLLER_ACTION2 might be omitted depending on type of object the message handles._

**Supported `CONTROLLER_REQUEST` keywords:** <br>
| **Message Type**                 | **Description**                            |
|----------------------------------|--------------------------------------------|
| CONTROLLER_REQUEST_ACTUATE       | Control of binary peripherals.             |
| CONTROLLER_REQUEST_POTENTIOMETER | Control of emulated potentiometers.        |
| CONTROLLER_REQUEST_SHT20         | Control of the SHT20 emulator task states. |

**RECIEVED MESSAGE STRUCTURE** <br>
`To_be_recieved = [ VALUE1, VALUE2* ]` <br>
_* VALUE2 might be omitted depending on type of object the message handles._ <br>
In case VALUE2 is used, it will be combined with VALUE1 to form a 16-bit number. In this case, VALUE1 is the lower part of the 16-bit number. In other words: 
> Combined_16_bit_value = (VALUE2 << 8) + VALUE1

***

### **`value receive`**

**DESCRIPTION** <br>
This message type is used when a value of a peripheral that the HiL_board controls is going to be read back to the client.
This can be things like button states or outputs from the MCU board that is required to assure a specific test can be verified. 

**TRANSMITTED MESSAGE STRUCURE** <br>
`To_be_transmitted = [ CONTROLLER_REQUEST, CONTROLLER_GET_GROUP, CONTROLLER_GET_OBJECT]` <br>
(note: CONTROLLER_REQUEST = CONTROLLER_REQUEST_GET.)

**Supported `CONTROLLER_GET_GROUP` keywords:**<br>
| **Message Type**                 | **Description**                            |
|----------------------------------|--------------------------------------------|
| CONTROLLER_GET_GROUP_BINARY      | Get state of binary peripherals.           |
| CONTROLLER_GET_GROUP_PWM         | Get duty cycle of PWM.                     |
| CONTROLLER_GET_GROUP_DATA_STREAMS| Get data received e.g. UART or SPI         |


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
| **`reply`**              | [VALUE1, VALUE2*]                                                                  |
| **`value change`**       | [ CONTROLLER_REQUEST, CONTROLLER_OBJECT, CONTROLLER_ACTION1, CONTROLLER_ACTION2* ] |
| **`value receive`**      | [ CONTROLLER_REQUEST, CONTROLLER_GET_GROUP, CONTROLLER_GET_OBJECT]                 | 


# 🔑  Table of supported keywords:

## **`value change`** transaction frame
| **Keyword** (`structure keyword`, **content keyword**)| **Defined Value**   | **Description**    |
|-------------------------------------------------------|---------------------|--------------------|
| `CONTROLLER_REQUEST`                                  |                     |                    |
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

## **`value receive`** transaction frame

| **Keyword** (`structure keyword`, **content keyword**)| **Defined Value**   | **Description**    |
|-------------------------------------------------------|---------------------|--------------------|
| `CONTROLLER_REQUEST`                                  |                     |                    |
| CONTROLLER_REQUEST_GET                                | 0                   |                    |
|                                                       |                     |                    |
| `CONTROLLER_GET_GROUP`                                |                     |                    |
| `CONTROLLER_GET_GROUP_BINARY`                         | 0                   |                    |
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
| `CONTROLLER_GET_GROUP_PWM`                            | 1                   |                    |
| PWM_MEASUREMENT                                       | 0                   |                    |
| `CONTROLLER_GET_GROUP_POT_OBJECTS`                    | 2                   |                    |
| HiL_Poti                                              | 0                   |                    |
| `CONTROLLER_GET_GROUP_DATA_STREAMS`                   | 3                   |                    |
| DATA_STREAM_OBJECTS_UART                              | 0                   |                    |
| DATA_STREAM_OBJECTS_DISPLAY                           | 1                   |                    |
| DATA_STREAM_OBJECTS_LIGHTS                            | 2                   |                    |








