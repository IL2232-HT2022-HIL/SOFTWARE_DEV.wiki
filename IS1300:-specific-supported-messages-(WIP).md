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




