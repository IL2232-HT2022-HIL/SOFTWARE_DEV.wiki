# 📖 Summary of Functions

**The following functions exists as of today:** 
|  `Function Name`                          | **Function Use**                | _**Location**_                | **Status**                |
|-------------------------------------------|---------------------------------|-------------------------------|---------------------------|
| **RobotFrameworkLib.py**                  |                                 |                               |                           |
| **`run_status`**                          | board diagnostics               | _RobotFrameworkLib.py_        |                           |
| **`turn_on`**                             | turn on instruction             | _RobotFrameworkLib.py_        |                           |
| **`turn_off`**                            | turn off instruction            | _RobotFrameworkLib.py_        |                           |
| **`push`**                                | push instruction                | _RobotFrameworkLib.py_        |                           |
| **`tune`**                                | tune instruction                | _RobotFrameworkLib.py_        |                           |
| **`set_temp`**                            | set temperature instruction     | _RobotFrameworkLib.py_        |                           |
| **`set_humi`**                            | set humidity instruction        | _RobotFrameworkLib.py_        |                           |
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
Includes:<br>
`HiL_client.py`

<details> 
<summary>

### `HiL_client_turn_on_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def turn_on_instruction(instruction):
```
**DESCRIPTION** <br>
None

**REQUIREMENTS**
None

**SPECIFIED INPUTS** <br>
```Python
None
```
usage : None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** 
None 

</details>










## HiL_client.py
Includes: <br>
`time`
`HiL_config.py`

<details> 
<summary>

### `HiL_client_turn_on_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def turn_on_instruction(instruction):
```
**DESCRIPTION** <br>
None

**REQUIREMENTS**
None

**SPECIFIED INPUTS** <br>
```Python
None
```
usage : None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** 
None 

</details>










## HiL_client_communication.py
Includes:<br>
`HiL_config.py`


<details> 
<summary>

### `HiL_client_turn_on_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def turn_on_instruction(instruction):
```
**DESCRIPTION** <br>
None

**REQUIREMENTS**
None

**SPECIFIED INPUTS** <br>
```Python
None
```
usage : None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** 
None 

</details>

