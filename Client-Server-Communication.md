# 📖 Overview

Once the adapter board has been developed, it is physically possible to connect the system under test to the HiL-board. The HiL-board is now in charge of both providing the stimulus needed to validate the system that is being tested, and also record the stimulus response. In order to extract any useful use case out of the HiL-board, a communication strategy needs to be established to tell the system what should be done, and how the information about the system performance is going to be provided back to its user. One way of commanding the HiL-board is to pre-program its onboard flash with a set of instructions that need to be carried out and later use visual queues to represent the test result. However, this strategy is limiting the system to only perform one set of tests and the user has to visually inspect the system to know if the test is successful or not. If a middle step is failed, this would be complex to track down, due to the lacking human interface or logging possibilities.  

In order to extend the functionality of the system, a self-developed HiL-client is introduced that will dynamically transmit, and receive data from the HiL-system. This client will receive a set of standardized instructions from a Robot Framework test file and will provide feedback on the test executions back to its user via logged Robot Framework reports. An overview of how the whole system is related can be found in the figure below: 

![Stack_overview](https://user-images.githubusercontent.com/51445907/212887756-a09875a1-2321-4c63-9fed-e6944e6f0725.png)



The HiL-client can be run on any personal computer with a USB interface. Communication between the HiL-client and the HiL-board is established through this USB link. The user starts by writing its test instructions in a .robot-file. This file supplies the Python Client with the necessary information on what instructions need to be executed, and what responses are expected back. The HiL-client translates the instructions to messages that are sent over the communication link. The messages follow a self-developed communication standard, which will be described later on this page. Once the messages reach the HiL-board, dedicated software handles the requests from the client and ensures that appropriate firmware actions are taken. The stimulus or response is then transmitted, or received, via the adapter board to the system-under-test. This page aims to explain how the communication between the Client and the Server is designed in order to translate a test case written in Robot Framework to actual hardware-altering events in the HiL-board. First, the fundamental principle of how instructions are written is explained. This part is then followed by an in-depth look at how the self-developed communication protocol is defined and what properties it is offering.

## 🛰️ Message structure between client and server

This project heavily relies on that code is written in both the programming languages Python and
C. It is therefore sought after to establish a communication strategy that is both easy to handle
in respective programming languages. Since C does not natively support data structures such
as dictionaries or strings, the communication is in a form that is by default supported by both
C and Python. It should also be trivial to encode messages into a form that can be transmitted
over Ethernet, UART or any other common communication protocol. At the same time, the
transmitted code should also be analyzable with measurement tools, such as oscilloscopes or
logic analyzers to make the system trivial to debug.


If all aspects were combined, it became evident through a first-principle design approach that
a **”Two language breakdown”** communication strategy was desired to solve the task. It is of
high priority that it should be possible to maintain a high level of readability and intuitiveness
of the test script that the user of the HiL-system writes. However, if these instructions were sent 
over to the HiL-server in its raw form, one might have difficulties implementing code in C to parse 
this information into useful actions. It is evidently undesired that the tester should need to write 
lines of actions with abstract language use or abbreviations for words instead of writing real sentences 
in order to make the parsing in the HiL-board software trivial. 

In order to get around the issue, it was decided to divide up every line of test instruction found in the
 .robot-file into several primitive "messages". The messages are sent one by one to the server, where they can be 
decoded and be responded to. After the instruction is read by the python client, which is interfacing with the test script, it
is broken down into its atomic components. While instructions might not be trivial to directly
translate into an array of integers that is sent from the client to the server, the messages are
aimed to be in a low abstraction form that is easy to decode on the server side. The messages
are still readable for humans, but only to the point where debugging the code is achievable.

To best explain the difference between an instruction and messages, an example of pushing a
button is shown:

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
Similar to how modern computers can run complex programs based on just a few different
CPU instructions, the same principle can be applied to this self-developed message structure.
Instructions can be based on simple messages, and those instructions can later be composed of
even more complex instructions, creating the endless potential for reusability and instruction
complexity. In this way, we can limit the amount of C code that need to be written and instead
use the great potential of python to let a developer quickly implement instructions that might 
fit the need of the application that will be tested. Furthermore, a developer implementing 
functions in python will not be dependent on board hardware in order to further develop the system. 

## Message Breakdown 



**From Client to Server:**

Every instruction, no matter how complex or trivial it might be, is broken down into messages
that are four bytes in size. What is common for every message sent from the client is that they
will always be four bytes. As of today, there exist two distinct message types, `value change` and `value receive`, that can be used
for transmission to the server. One of the message types is used when outputting states of the
HiL-board is requested and one type is used for data collection from the HiL-board.

Since the supported messages may be different for every HiL-system in existence, this section only specifies the guidelines to how a particular message type is going to be defined. It is completely up to a developer of a HiL-system utilising this communication framework what messages will be supported, and what the particular keywords should be.

<details> 
<summary>

### `Message Type: value change (4 Bytes)`

</summary>

**Structure:** <br>
`[CONTROLLER_REQUEST, CONTROLLER_OBJECT, CONTROLLER_ACTION1, CONTROLLER_ACTION2*]`

**Description** <br>
This message type is used when a value of a peripheral that the HiL-board controls are going to be changed. This can be things like button states, emulated sensor values or initiation of certain functions. The message consists of three distinct parts: The Request, The Object and The Action. 


`The request:` (1 Byte) <br>
The request specifies what kind of message that is sent. It could for example specify that we want to change one of the button states, change an emulated sensor value or demand specific data from the Server. The request keyword enable a developer to group together peripherals and objects with similar behaviour. For example, since all binary digital outputs from a microcontroller will use the same micro controller commands and be treated the same way, peripheral specific parsing can be done on this general level to cover all digital outputs specified in the message. This lead to great modularity and reusability of the code. 


`The object:` (1 Byte) <br>
While the request specifies the type of message, the object keyword specifies more precisely what state is going to be changed. For example, if the request specified that a button will change state, the object would specify which button should be changed. In the case where the request would be to change a particular emulated sensor value coming from a task with multiple states, like the SHT20 sensor emulator, the object would specify which of the emulated values should change.


`The action:` (1-2 Byte(s)) <br>
Now when both the type of message, and the specific object that is being changed has been identified, it is now time to specify the new state that is requested from the client. The action keywords contain the actual requested state that will be enforced on a specific peripheral or emulated state. If a switch is going to be switched on, the action keyword would specify this. Depending on the selected object, the action can be sent as 2 integers to handle situations where 16-bit values are required, for example when a 12-bit DAC value has to be specified.

</details> 





<details> 
<summary>

### `Message Type: value recieve (4 Bytes)`

</summary>


**Structure:** <br>
`[CONTROLLER_REQUEST, CONTROLLER_GET_GROUP, CONTROLLER_GET_OBJECT, CONTROLLER_GET_ACTION]`

**Description** <br>
This message type is used when a value of a peripheral that the HiL-board controls are going to be read back to the client. This can be things like button states or outputs from the MCU board that are required to assure a specific test can be verified. The structure of this message is similar to the `value change` frame, with a few modifications. The reason why this message type exists is that it was found that the decoding of the message in the server would be simplified by introducing a different type of message. The message contains the following fields: The Request, The Object group, The object and the Action. 

`The request: (1 Byte)`<br>
The request value is reserved to be GET, which is the state that will tell the server to start decoding a value receive message type instead of a value change type. 

`The object group: (1 Byte)` <br>
The object group specifies what type of information is desired. Objects with similar state structures can be handled in the same way. For example, all binary state objects could be grouped together and be treated the same. Similarly, every type of buffer that needs to be read back to the client also shares the same kind of properties. 

`The object: (1 Byte)` <br>
To be able to distinguish between different objects with similar properties, a byte is reserved to be able to select one particular object. This byte replaces one of the action bytes in the receive type, which is the primary reason why the receive type was created. 

`The Action: (1 Byte)` <br>
The action byte is a byte that may be used to further break down the request. If, for example, an object is a buffer, one value of the action could reset the buffer to be read, and another value could tell the server to supply the next value. 

</details> 


**From Server to Client:**

A single type of message from the server to the client exist as of today, which is conveniently called the `response message`.
This lightweight message type is a reply coming from the server that only consists of two bytes. In order to provide validity of every response back to the client, 4 bits are reserved for status messages and 12 bits are reserved for the actual response. If the
user of the system tries to access a button state that does not exist, an message with content in bits 12-15 can be sent back to the client from the server, indicating that an error has been generated while the request was received. 16 different error codes can therefore be defined for each type of message and the returned status bits can be assigned a meaning in the client. 

![Response_structure](https://user-images.githubusercontent.com/51445907/212887548-5fae599a-5a89-40cf-ae5b-dcbe9e04951b.png)

**Structure:** <br>
`[VALUE1,VALUE2]`

## Encoding and Decoding of Messages

In order to make the core messages sent from the client easily readable for humans, easy to decode in the C-code and always be able to maintain a constant 4 byte size, a CAN dbc-file like encoding/decoding strategy is put in place. In a dbc-file, the meaning of every bit and byte of a message with a unique message ID is stored locally on the device that receives the messages. In that way, the naming of variables have no impact on the amount of information that needs to be sent from one point to another in a network. The HiL-system share a lot of similarities to how a system with a CAN bus connection would interact with its surrounding. A key aspect of the HiL system is that the client should only be seen as an extension of the HiL-server from a functionality perspective. Since the offered functionality of the HiL-server is known, and that code can be rewritten and uploaded to both the server and the client, we can anticipate every message that is going to be sent from the client and make update to the firmware if needed. Therefore, applying the same methodology of detaching names from content that is used in CAN-bus systems can be applied to this system. 

In order to achieve this behaviour, there exist a file on the client side ([`HiL_config.py`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_config.py)) and a file on the server side ([`HiL_config.h`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Board-code/HiL_Board/HiL_code/Inc/HiL_config.h)) that are referred to as configure files. These two files contain the encoding and decoding instructions to convert strings of any size in the client to 8-bit integers that is sent to the HiL-server. Additionally, peripheral parameters such as ADC resolution and voltage reference values can be stored in these files. These files could be different for every platform, and be adapted to every need. For example, one HiL-platform may have a different set of buttons
with different names compared to another system under test.

A great addition to encode data as integers instead of strings is the fact that the programming language C does not handle strings very well. However, we still want to be able to produce readable code without if-statements containing pure integers as reference values for certain actions. The reader should be remembered that this project should not be dependent on the target system-under-test. It should rather be able to adapt itself for future project that may need to be tested automatically. The core idea is to find a way to to handle the parsing of the incoming message in C as if we dealt with strings, but we use integers as compare values instead. In order to solve this task, [switch statements](https://en.wikipedia.org/wiki/Switch_statement) are used alongside with names of the requests, objects and actions as pre-defined values coming from the configure file as the cases. Since the constant values are simply placeholders for integers that gets replaced in compile time, the name length will have no impact on computational time. From a user perspective, the parsing will look no different compared to using python dictionaries. By using the `default` case, undefined keywords, names, objects and actions can be caught and error messages can be sent back to the client. This strategy therefore also offers great input protection and mitigate the risk of crashes due to undefined input code. 

The code below illustrate an example of how a message can be decoded using switch cases. The request (byte 0) can be found by comparing the incoming byte value, located in `recieved_data[CONTROLLER_REQUEST]` to the defined values of GET (0), ACTUATE (1), POTENTIOMETER (2):
```C
switch(recieved_data[CONTROLLER_REQUEST])
{
	case CONTROLLER_REQUEST_GET: 

		HiL_controller_send_message();
		break;

	case CONTROLLER_REQUEST_ACTUATE:
			
		controller_reply[CONTROLLER_VALUE1] =  HiL_mcu_commands_binary_action( recieved_data[CONTROLLER_OBJECT],
										       recieved_data[CONTROLLER_ACTION1]);	
		HiL_gateway_transmit_message(controller_reply[CONTROLLER_VALUE1],
	                                     controller_reply[CONTROLLER_VALUE2]);			
		break;

	case CONTROLLER_REQUEST_POTENTIOMETER:
	
		controller_reply[CONTROLLER_VALUE1] = HiL_mcu_commands_potentiometer_emulator( recieved_data[CONTROLLER_ACTION1],
											       recieved_data[CONTROLLER_ACTION2]);
		HiL_gateway_transmit_message(controller_reply[CONTROLLER_VALUE1],
		                             controller_reply[CONTROLLER_VALUE2]);
		break;

       default: 

		// Reply with error
		controller_reply[CONTROLLER_VALUE1] = CONTROLLER_ERROR_UNSPECIFIED;

		HiL_gateway_transmit_message( controller_reply[CONTROLLER_VALUE1],
			                      controller_reply[CONTROLLER_VALUE2]);
....
```

This list summarises the clear benefits of the encoding/decode strategy:
* Every message is always 4 bytes long.
* Every message variable name have no effect on computational time.
* Undefined messages get easily captured by default switch cases, and can be dealt with accordingly. 
* The C code is readable until compile time, but does not utilise any string comparisons. 

The only crucial part of the encoding and decoding process is that all messages agree with the defined communication strategy found on this page, and that the client side and server side have the same integer selected for every keyword. This can easily be established if a script is developed that auto-generates the configure [`HiL_config.py`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_config.py) based on the [`HiL_config.h`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Board-code/HiL_Board/HiL_code/Inc/HiL_config.h) file. This feature does not exists today, so the developer will have to make sure the config files matches manually.  

## 💬 Message Transactions

## Core Concept
The final step in the communication protocol is the transaction structure. The communication scheme consists of a "Call-and-response" interaction, where the Client is in full control of the messages sent back and forth between the client and server.

Every transaction start with an asynchronous request from the client. In order to validate every message that is sent from the Python Client, the server is expected to respond. For example, if the client would send a message to turn on a particular switch, the server would try to decode the message, perform the request and return a command indicating if the message was successfully managed. The same behaviour is utilised when information is sent from the server. As previously mentioned, 12 bits will be used to send back reply information, and 4 bits are reserved for status/error codes. 

If the server is not able to complete the request from the client, an error code can be sent back, which will be handled inside the client with pre-defined meaning of every error code. The Python Client could for example receive an error code indicating that the switch the user tries to actuate is in fact non-existent. This could for example happen if the code developer updates the python client with new switch functionality, but forgets to update the code on the board side. Another possible cause could be that the code developer is using a configure file that is meant to be used for another HiL-platform. The transactions are designed in this way to be able to track down errors down to a single message and also mitigate the risk of overflowing message buffers on the HiL-server side. 

## Message manipulation

A big challenge with the communication transaction design is the fact that only one command can get sent at a time and only 2 bytes of data can be received at a time. This means that particular actions, such as turning on all buttons at once, is not natively supported as of today. Furthermore, receiving a data stream might seem like an impossible task too. In order to still be able to receive a data buffer from the server, the messages sent from the client can be creatively implemented. To motivate this claim, a transmission of a UART buffer could serve as a good example:

If the buffer is 128 bytes long, it can't be sent with one reply back to the server. In order to still receive all 128 bytes, the client can utilise the define message structure to command the server to reply with 1 byte of the buffer at a time. Two `action` values of the `value receive` message type can be defined: one value that will reset the buffer pointer, and one value that will get the value being pointed at, and then iterate the pointer value by one. In this way, a reset message can be sent first, followed by 128 "get next byte" messages. This makes the system be able to extract a buffer of any size, only using 4 bytes of command information. 

## Summary 

The general strategy for the message transactions are as following: <br>
* One message only control one feature of the HiL_board (not multiple buttons at the time for example). If a user want to engage several buttons at once, this feature has to be abstracted in the python client code.
* Every message to the HiL_board result in a reply (with request information or status of request).
* If no reply received, something went wrong and the test is failed due to server timeout.
* If more than 12 bits of data is requested from the server at a time, several requests need to be sent from the client and later be stitched together in the client software. 




# Examples of The Communication Strategy in Action

## Commanding digital outputs

If a user would want to turn on a led with a switch (SW5), the `value change` message type composed by keywords found in the __HiL_config.h_ files could be:<br />
`Request` = ACUTATE (defined as 0)<br>
`Object `  = SW5 (defined as 0)<br>
`Action1` = ON (defined as 1)<br>
`Action2` = Not used <br>

.. Which create the message:
`ACTUATE SW5 ON` <br>
With encoding, it could be translated into: <br>
`[0,0,1,0]` <br>
and sent as: <br>
`0 -> 0 -> 1 -> 0`

Let's now assume that it is desired to turn on switch SW5 for one second. This is what would happen in the HiL-Client: 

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

**Client Server interaction** <br>
**Client:** 
`ACTUATE SW5 ON` <br>
**Server:** 
`OK`<br>

..1 second delay..

**Client:** 
`ACTUATE SW5 OFF` <br>
**Server:** 
`OK`<br>


## Reading buffers

If a user would want to read a UART buffer stored in memory of the server: 


The `value receive` message type composed by keywords found in the __HiL_config.h_ files could be:<br />
`Request` = GET (defined as 0)<br>
`Object Group` = DATA_STREAMS (defined as 4)<br>
`Object` = UART (defined as 1)<br>
`Action` = reset (defined as 0), next_byte (defined as 1) <br>

.. Which create the message(s): <br>
`GET DATA_STREAMS UART reset` <br>
`GET DATA_STREAMS UART next_byte` <br>

With encoding, it could be translated into: <br>
`[0,4,1,0]` <br>
`[0,4,1,1]` <br>

**The overall structure** <br>
`Instruction` -> `Messages` -> `Arrays`

**Step-by-step** <br>

`Instruction` <br>

```
read UART
```

`Messages` <br>

```
`GET DATA_STREAMS UART reset` <br>
`GET DATA_STREAMS UART next_byte` <br>
`GET DATA_STREAMS UART next_byte` <br>
...
`GET DATA_STREAMS UART next_byte` <br>
```

`Arrays` <br>
```
`[0,4,1,0]` <br>
`[0,4,1,1]` <br>
`[0,4,1,1]` <br>
...
`[0,4,1,1]` <br>
```

**Client Server interaction** <br>
**Client:** 
`GET DATA_STREAMS UART reset` <br>
**Server:** 
`OK`<br>
**Client:** 
`GET DATA_STREAMS UART next_byte` <br>
**Server:** 
`H`<br>
**Client:** 
`GET DATA_STREAMS UART next_byte` <br>
**Server:** 
`E`<br>
**Client:** 
`GET DATA_STREAMS UART next_byte` <br>
**Server:** 
`L`<br>
....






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






