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
| **`HiL_client_communication_encode`**     | Encode message for transmission | _HiL_client_communication.py_ |                           |
| **`HiL_client_communication_decode`**     | Decode received message         | _HiL_client_communication.py_ |                           |
| **`HiL_client_communication_transmit`**   | transmit message                | _HiL_client_communication.py_ |                           |
| **`HiL_client_communication_recieve`**    | receive  message                | _HiL_client_communication.py_ |                           |

# 🔍 Detailed Function Description

## RobotFrameworkLib.py
**Includes** <br>
`HiL_client.py`






## HiL_client.py
**Includes** <br>
`time`
`HiL_config.py`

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
```
**DESCRIPTION** <br>
This function take an instruction and convert it to an integer array according to the keywords found in the `HiL_config.py` file. 

**REQUIREMENTS** <br>
None

**SPECIFIED INPUTS** <br>
```Python
instruction
```
usage : A string containing the message to be sent to the HiL server. 

**SPECIFIED OUTPUT** <br>
An integer array containing the encoded message.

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

### `HiL_client_communication_recieve`

</summary>

> Location: _HiL_client_communication.py_

```Python
def HiL_client_communication_recieve(message_array):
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

