# 📖 Summary of Functions

**The following functions exists as of today:** 
|  `Function Name`                          | **Function Use**                | _**Location**_                | **Status**                |
|-------------------------------------------|---------------------------------|-------------------------------|---------------------------|
| **RobotFrameworkLib.py**                  |                                 |                               |                           |
| **`run_status`**                          | board diagnostics               | _RobotFrameworkLib.py_        |  ✅ Functional            |
| **`turn_on`**                             | turn on instruction             | _RobotFrameworkLib.py_        |  ✅ Functional            |
| **`turn_off`**                            | turn off instruction            | _RobotFrameworkLib.py_        |  ✅ Functional            |
| **`push`**                                | push instruction                | _RobotFrameworkLib.py_        |  ✅ Functional            |
| **`tune`**                                | tune instruction                | _RobotFrameworkLib.py_        |  ✅ Functional            |
| **`set_temp`**                            | set temperature instruction     | _RobotFrameworkLib.py_        |  ✅ Functional            |
| **`set_humi`**                            | set humidity instruction        | _RobotFrameworkLib.py_        |  ✅ Functional            |
| **HiL_client.py**                         |                                 |                               |                           |
| **`HiL_client_turn_on_instruction`**      | turns on binary object          | _HiL_client.py_               |                           |
| **`HiL_client_turn_off_instruction`**     | turns off binary object         | _HiL_client.py_               |                           |
| **`HiL_client_push_instruction`**         | time based activation           | _HiL_client.py_               |                           |
| **`HiL_client_tune_instruction`**         | potentiometer control           | _HiL_client.py_               |                           |
| **`HiL_client_set_temp_instruction`**     | SHT20 temperature selection     | _HiL_client.py_               |                           |
| **`HiL_client_set_humi_instruction`**     | SHT20 humidity selection        | _HiL_client.py_               |                           |
| **HiL_client_communication.py**           |                                 |                               |                           |
| **`HiL_client_communication_encode`**     | Encode message for transmission | _HiL_client_communication.py_ | ✅ Functional             |
| **`HiL_client_communication_decode`**     | Decode received message         | _HiL_client_communication.py_ | ✔️  Implemented            |
| **`HiL_client_communication_transmit`**   | transmit message                | _HiL_client_communication.py_ |                           |
| **`HiL_client_communication_recieve`**    | receive  message                | _HiL_client_communication.py_ |                           |

# 🔍 Detailed Function Description

## RobotFrameworkLib.py
**Includes** <br>
`HiL_client.py`
`HiL_client_communication.py`
`HiL_config`






## HiL_client.py
**Includes** <br>
`time`
`HiL_config.py`

<details> 
<summary>

### `HiL_client_POTEN_DAC`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_POTEN_ADC(decimal_string):
```
**DESCRIPTION** <br>
This function works as an "Analog to Digital Converter" for the potentiometer in Python client. To match the 12-bit ADC on the board, the aimed voltage (a decimal string from the Robot Framework side) should also be transferred into a 12-bit value. Restricted by the USB communication protocol, only 8 bits can be transferred at one time. Therefore, we use two integers (16 bits) to represent this 12-bit ADC value. 

In this function, the decimal value will first be quantized to 2^ADC_RESOLUTION(12) levels with regard to the ADC_REFERENCE(3.3) for the potentiometer. Then this generated bit value will then be presented in 2 integers. The first integer (8 bits) presents the lower part of this bit value, and the second integer (8 bits) presents the upper part of this bit value.

**REQUIREMENTS** <br>
* Input is a string, and it is split from a string that is generated from the user(TA) input on Robot Framework.
* This function should be used in close relation to the encoding part for communication protocol.

**SPECIFIED INPUTS** <br>
```Python
decimal_string
```
usage : Decimal string split from a string that is generated from the user(TA) input on Robot Framework

**SPECIFIED OUTPUT** <br>
[int_lower,int_upper]

**ADDITIONAL COMMENTS** <br>
* The output of this function is rounded.

</details>




<details> 
<summary>

### `HiL_client_turn_on_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_turn_on_instruction(instruction):
```
**DESCRIPTION** <br>
None

**REQUIREMENTS** <br>
None

**SPECIFIED INPUTS** <br>
```Python
None
```
usage : None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None 

</details>




<details> 
<summary>

### `HiL_client_turn_off_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_turn_off_instruction(instruction):
```
**DESCRIPTION** <br>
None

**REQUIREMENTS** <br>
None

**SPECIFIED INPUTS** <br>
```Python
None
```
usage : None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None 

</details>



<details> 
<summary>

### `HiL_client_push_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_push_instruction(instruction):
```
**DESCRIPTION** <br>
None

**REQUIREMENTS** <br>
None

**SPECIFIED INPUTS** <br>
```Python
None
```
usage : None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None 

</details>



<details> 
<summary>

### `HiL_client_tune_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_tune_instruction(instruction):
```
**DESCRIPTION** <br>
None

**REQUIREMENTS** <br>
None

**SPECIFIED INPUTS** <br>
```Python
None
```
usage : None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None 

</details>




<details> 
<summary>

### `HiL_client_set_temp_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_set_temp_instruction(instruction):
```
**DESCRIPTION** <br>
None

**REQUIREMENTS** <br>
None

**SPECIFIED INPUTS** <br>
```Python
None
```
usage : None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None 

</details>




<details> 
<summary>

### `HiL_client_set_humi_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_set_humi_instruction(instruction):
```
**DESCRIPTION** <br>
None

**REQUIREMENTS** <br>
None

**SPECIFIED INPUTS** <br>
```Python
None
```
usage : None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None 

</details>







## HiL_client_communication.py
**Includes** <br>
`HiL_config.py`
`serial`


<details> 
<summary>

### `HiL_client_communication_encode`

</summary>

> Location: _HiL_client_communication.py_

```Python
def HiL_client_communication_encode(instruction):

    string_list = message.split(" ")
    
    controller_request = CONTROLLER_REQUEST[string_list[0]]
    controller_object  = CONTROLLER_OBJECTS[string_list[1]]

    if string_list[2] in CONTROLLER_ACTIONS:
        controller_action1 = CONTROLLER_ACTIONS[string_list[2]]
    else:
        controller_action1 = int(string_list[2])

    if len(string_list) != 4: # in case last byte not used
        controller_action2 = 0 # dummy byte
    
    elif string_list[3] in CONTROLLER_ACTIONS:
        controller_action2 = CONTROLLER_ACTIONS[string_list[3]]
    
    else:
        controller_action2 = int(string_list[3])
    
    return [controller_request, controller_object, controller_action1, controller_action2]
```
**DESCRIPTION** <br>
This function take an instruction and convert it to an integer array according to the keywords found in the `HiL_config.py` file. 
All messages are converted into 4 bytes of data sent from the HiL_client to the HiL_board. As described in the [`Client Server Communication Flow`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/Client-Server-Communication-Flow#-message-transaction-definitions) page, the message follows a standard such that all current and future messages are using the same format. 

**REQUIREMENTS** <br>
Must follow the [`Client Server Communication Flow`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/Client-Server-Communication-Flow#-message-transaction-definitions) specification

**SPECIFIED INPUTS** <br>
```Python
instruction
```
usage : A string containing the message to be sent to the HiL server, which is in the intermediate message format found in the [Client Server Communication Flow](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/Client-Server-Communication-Flow) wiki page.

**SPECIFIED OUTPUT** <br>
A 4-byte integer array containing the encoded message.

**ADDITIONAL COMMENTS** <br>
None 

</details>



<details> 
<summary>

### `HiL_client_communication_decode`

</summary>

> Location: _HiL_client_communication.py_

```Python
def HiL_client_communication_decode(message_array):
```
**DESCRIPTION** <br>
This function take the received array from the HiL_server. The array consists of two bytes that are going to be added together by forming a 16-bit value where the first element is the lower 8 bits and the second element contain the upper 8 bits.   

**REQUIREMENTS** <br>
None

**SPECIFIED INPUTS** <br>
```Python
message_array
```
usage : 2-byte integer array. 

**SPECIFIED OUTPUT** <br>
A 16-bit value that is created by the two array elements

**ADDITIONAL COMMENTS** <br>
None 

</details>




<details> 
<summary>

### `HiL_client_communication_transmit`

</summary>

> Location: _HiL_client_communication.py_

```Python
def HiL_client_communication_transmit(message_array):
```
**DESCRIPTION** <br>
This function take the encoded array that is supplied from the `HiL_client_encode` function and transmit it with the chosen communication link. The array consists of four bytes that will later be decoded in the HiL-server. 

**REQUIREMENTS** <br>
Element 0 of the array is sent first. 

**SPECIFIED INPUTS** <br>
```Python
message_array
```
usage : 4-byte integer array. 

**SPECIFIED OUTPUT** <br>
None 

**ADDITIONAL COMMENTS** <br>
None 

</details>




<details> 
<summary>

### `HiL_client_communication_recieve`

</summary>

> Location: _HiL_client_communication.py_

```Python
def HiL_client_communication_recieve():
```
**DESCRIPTION** <br>
After the `HiL_client_communication_transmit` has been executed, this function make sure that the expected response from the HiL-server gets captured over the selected communication link and supplied to the client as a 2-byte integer array. 

**REQUIREMENTS** <br>
None 

**SPECIFIED INPUTS** <br>
None

**SPECIFIED OUTPUT** <br>
A 2-byte integer array where element 0 is the first byte that was received.

**ADDITIONAL COMMENTS** <br>
None 

</details>

