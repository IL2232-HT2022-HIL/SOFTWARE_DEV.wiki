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
| Poti                                                  | 0                   |                    |
| `CONTROLLER_GET_GROUP_DATA_STREAMS`                   | 3                   |                    |
| DATA_STREAM_OBJECTS_UART                              | 0                   |                    |
| DATA_STREAM_OBJECTS_DISPLAY                           | 1                   |                    |
| `CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS`                 | 4                   |                    |
| TL3_RED                                               | 1<<0                |                    |
| TL3_YELLOW                                            | 1<<1                |                    |
| TL3_GREEN                                             | 1<<2                |                    |
| TL4_RED                                               | 1<<3                |                    |
| TL4_YELLOW                                            | 1<<4                |                    |
| TL4_GREEN                                             | 1<<5                |                    |
| TL2_RED                                               | 1<<6                |                    |
| TL2_YELLOW                                            | 1<<7                |                    |
| TL2_GREEN                                             | 1<<8                |                    |
| PL2_RED                                               | 1<<9                |                    |
| PL2_GREEN                                             | 1<<10               |                    |
| PL2_BLUE                                              | 1<<11               |                    |
| TL3_RED                                               | 1<<12               |                    |
| TL3_YELLOW                                            | 1<<13               |                    |
| TL3_GREEN                                             | 1<<14               |                    |
| PL1_RED                                               | 1<<15               |                    |
| PL1_GREEN                                             | 1<<16               |                    |
| PL1_BLUE                                              | 1<<17               |                    |


#Python configure file:

```Python
#DEBUG LEVELS:
DEBUG_L = 0
VIRTUAL_SERVER = 0

#READABILITY ENCHANCEMENTS (DON'T MODIFY,CONSTANT VALUES)
OK = 0

#MACROS
DAC_RESOLUTION = 12
DAC_REFERENCE  = 3.3

ADC_RESOLUTION = 12
ADC_REFERENCE  = 3.3

TIME_UNITS = {
"second"         : 1,
"seconds"        : 1,
"millisecond"    : 1000, 
"milliseconds"   : 1000
}

BINARY_VALUES = {
""    : 0,
"OFF" : 0,
"ON"  : 1
}


#-----------------------------
#FOR USB COMMUNICATION:

COM_PORT      = ""
USB_BAUD_RATE = 115200


#-----------------------------
#DATA STREAM BUFFERS:

UART_BUFFER_SIZE = 128 


#-----------------------------

class ControllerObjectClass():
	def __init__(self, object_value, object_group):
		self.object_value     = object_value
		self.object_get_group = object_group

CONTROLLER_REQUEST = {
"CONTROLLER_REQUEST_GET"           :0,
"CONTROLLER_REQUEST_ACTUATE"       :1,   
"CONTROLLER_REQUEST_POTENTIOMETER" :2, 
"CONTROLLER_REQUEST_SHT20"         :3
}
		
CONTROLLER_GET_GROUPS = {
"CONTROLLER_GET_GROUP_BINARY"         : ControllerObjectClass(0 ,"CONTROLLER_GET_GROUP_BINARY"),
"CONTROLLER_GET_GROUP_PWM"            : ControllerObjectClass(1, "CONTROLLER_GET_GROUP_PWM"),
"CONTROLLER_GET_GROUP_POT_OBJECTS"    : ControllerObjectClass(2 ,"CONTROLLER_GET_GROUP_POT_OBJECTS"),
"CONTROLLER_GET_GROUP_DATA_STREAMS"   : ControllerObjectClass(3 ,"CONTROLLER_GET_GROUP_DATA_STREAMS"),
"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS" : ControllerObjectClass(4 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS")
}

BINARY_OBJECTS = {
"SW5"             : ControllerObjectClass(0 ,"CONTROLLER_GET_GROUP_BINARY"),
"SW6"             : ControllerObjectClass(1 ,"CONTROLLER_GET_GROUP_BINARY"),
"SW7"             : ControllerObjectClass(2 ,"CONTROLLER_GET_GROUP_BINARY"),
"SW8"             : ControllerObjectClass(3 ,"CONTROLLER_GET_GROUP_BINARY"),
"button3_A"       : ControllerObjectClass(4 ,"CONTROLLER_GET_GROUP_BINARY"),
"button3_B"       : ControllerObjectClass(5 ,"CONTROLLER_GET_GROUP_BINARY"),
"button3_C"       : ControllerObjectClass(6 ,"CONTROLLER_GET_GROUP_BINARY"),
"button3_D"       : ControllerObjectClass(7 ,"CONTROLLER_GET_GROUP_BINARY"),
"button3_center"  : ControllerObjectClass(8 ,"CONTROLLER_GET_GROUP_BINARY"),
"TL1_Car"         : ControllerObjectClass(9 ,"CONTROLLER_GET_GROUP_BINARY"),
"TL2_Car"         : ControllerObjectClass(10,"CONTROLLER_GET_GROUP_BINARY"),
"TL3_Car"         : ControllerObjectClass(11,"CONTROLLER_GET_GROUP_BINARY"),
"TL4_Car"         : ControllerObjectClass(12,"CONTROLLER_GET_GROUP_BINARY"),

"USR_LED1"        : ControllerObjectClass(13,"CONTROLLER_GET_GROUP_BINARY"),
"USR_LED2"		  : ControllerObjectClass(14,"CONTROLLER_GET_GROUP_BINARY")
}

SHT20_OBJECTS  = {
"TEMP_SENSOR"     : ControllerObjectClass(0 ,"SHT20_OBJECTS"),
"HUMI_SENSOR"     : ControllerObjectClass(1 ,"SHT20_OBJECTS"),
}

POT_OBJECTS    = {
"Poti"            : ControllerObjectClass(0 ,"CONTROLLER_GET_GROUP_POT_OBJECTS")
}

PWM_OBJECTS = {
"PWM_MEASUREMENT" : ControllerObjectClass(0,"CONTROLLER_GET_GROUP_PWM")
}

DATA_STREAM_OBJECTS = {
"UART"            : ControllerObjectClass(0,"CONTROLLER_GET_GROUP_DATA_STREAMS"),
"DISPLAY"		  : ControllerObjectClass(1,"CONTROLLER_GET_GROUP_DATA_STREAMS"),
}


TRAFFIC_LIGHT_OBJECTS = {

#ORDER IN BINARY:
#(MSB) PL1_B, PL1_G, PL1_R, TL1_G, TL1_Y, TL1_R, PL2_B, PL2_G, PL2_R, ->
#      TL2_G, TL2_Y, TL2_R, TL4_G, TL4_Y, TL4_R, TL3_G, TL3_Y, TL3_R (LSB)


"TRAFFIC_LIGHTS"    : ControllerObjectClass(100,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),	

#predefines states							 #PL1 TL1 PL2 TL2 TL4 TL3
"ALL_ON"            : ControllerObjectClass(0b111_111_111_111_111_111,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"ALL_RED"	        : ControllerObjectClass(0b001_001_001_001_001_001,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),

"HORIZONTAL_YELLOW" : ControllerObjectClass(0b001_010_001_001_001_010,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"HORIZONTAL_GREEN"  : ControllerObjectClass(0b001_100_001_001_001_100,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),

"VERTICAL_YELLOW"   : ControllerObjectClass(0b001_001_001_010_010_001,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"VERTICAL_GREEN"    : ControllerObjectClass(0b001_001_001_100_100_001,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),

#individual states

"TL3_RED"           : ControllerObjectClass(1<<0 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"TL3_YELLOW"        : ControllerObjectClass(1<<1 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"TL3_GREEN"         : ControllerObjectClass(1<<2 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),

"TL4_RED"           : ControllerObjectClass(1<<3 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"TL4_YELLOW"        : ControllerObjectClass(1<<4 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"TL4_GREEN"         : ControllerObjectClass(1<<5 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),

"TL2_RED"           : ControllerObjectClass(1<<6 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"TL2_YELLOW"        : ControllerObjectClass(1<<7 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"TL2_GREEN"         : ControllerObjectClass(1<<8 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),

"PL2_RED"           : ControllerObjectClass(1<<9 ,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"PL2_GREEN"         : ControllerObjectClass(1<<10,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"PL2_BLUE"          : ControllerObjectClass(1<<11,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),

"TL1_RED"           : ControllerObjectClass(1<<12,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"TL1_YELLOW"        : ControllerObjectClass(1<<13,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"TL1_GREEN"         : ControllerObjectClass(1<<14,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),

"PL1_RED"           : ControllerObjectClass(1<<15,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"PL1_GREEN"         : ControllerObjectClass(1<<16,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS"),
"PL1_BLUE"          : ControllerObjectClass(1<<17,"CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS")

}


CONTROLLER_OBJECTS = CONTROLLER_GET_GROUPS | BINARY_OBJECTS | SHT20_OBJECTS | POT_OBJECTS | PWM_OBJECTS | DATA_STREAM_OBJECTS | TRAFFIC_LIGHT_OBJECTS
CONTROLLER_ACTIONS = BINARY_VALUES 
```


# Server configuration file:

```C
/*
 * HiL_config.h
 *
 *  Created on: Oct 24, 2022
 *      Author: Holger
 */

#ifndef HIL_CONFIG_H_
#define HIL_CONFIG_H_

// FOR DEBUG
#define CONTROLLER_INFO 0


// -------------------------------------
// BUFFER SIZES

#define HIL_UART_BUFFER_SIZE 128


// -------------------------------------
// KEYWORDS FOR PARSING

// KEYWORDS FOR VALUE CHANGE MESSAGES
#define CONTROLLER_REQUEST 0
#define CONTROLLER_OBJECT  1
#define CONTROLLER_ACTION1 2
#define CONTROLLER_ACTION2 3

// FOR VALUE RECEIVE MESSAGES
#define CONTROLLER_GET_GROUP  1
#define CONTROLLER_GET_OBJECT 2
#define CONTROLLER_GET_ACTION 3

// FOR REPLY
#define CONTROLLER_VALUE1 0
#define CONTROLLER_VALUE2 1


// -------------------------------------
// CONTROLLER_REQUESTS

#define CONTROLLER_REQUEST_GET            0 // Get data from server
#define CONTROLLER_REQUEST_ACTUATE        1 // Button/switch stimuli
#define CONTROLLER_REQUEST_POTENTIOMETER  2 // Potentiometer emulation
#define CONTROLLER_REQUEST_SHT20          3 // SHT20 emulator stimuli


// -------------------------------------
// GET GROUPS

#define CONTROLLER_GET_GROUP_BINARY 	  	0
#define CONTROLLER_GET_GROUP_PWM	      	1 // Measure PWM duty cycle
#define CONTROLLER_GET_GROUP_POT_OBJECTS  	2
#define CONTROLLER_GET_GROUP_DATA_STREAMS 	3 // Get data from e.g UART
#define CONTROLLER_GET_GROUP_TRAFFIC_LIGHTS 4 // Get data from SPI for traffic lights.


// -------------------------------------
// CONTROLLER_OBJECTS

// BINARY_OBJECTS
#define HiL_SW5            0
#define HiL_SW6            1
#define HiL_SW7            2
#define HiL_SW8            3
#define HiL_button3_A      4
#define HiL_button3_B      5
#define HiL_button3_C      6
#define HiL_button3_D      7
#define HiL_button3_center 8
#define HiL_TL1_Car        9
#define HiL_TL2_Car        10
#define HiL_TL3_Car        11
#define HiL_TL4_Car        12

#define USR_LED1		   13
#define USR_LED2		   14


// SHT20_OBJECTS
#define HiL_SHT20_TEMPERATURE 0 
#define HiL_SHT20_HUMIDITY    1 

// POTENTIOMETER OBJECTS
#define HiL_Poti 0

// PWM_OBJECTS
#define PWM_MEASUREMENT 0

// DATA_STREAM_OBJECTS
#define DATA_STREAM_OBJECTS_UART 	 0
#define DATA_STREAM_OBJECTS_DISPLAY  1


// -------------------------------------
// ACTIONS

#define OFF 0
#define ON  1
#define GPIO_PIN_RESET 0
#define GPIO_PIN_SET   1


// -------------------------------------
// ERROR CODES

#define CONTROLLER_ERROR_UNSPECIFIED 1
#define CONTROLLER_ERROR_NO_SUPPORT  2
#define CONTROLLER_ERROR_BAD_REQUEST 3


#endif /* HIL_CONFIG_H_ */




```






