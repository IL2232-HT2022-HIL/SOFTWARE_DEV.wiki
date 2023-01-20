


# 📖 Summary of Functions

**The following functions exists as of today:** 
|  `Function Name`                          | **Function Use**                     | _**Location**_            | **Status**                |
|-------------------------------------------|--------------------------------------|---------------------------|---------------------------|
| **HiL_mcu_commands**                      |                                      |                           |                           |
| `HiL_mcu_commands_potentiometer_emulator` | Potentiometer Emulation              | _HiL_mcu_commands(.c/.h)_ | ✅ Implemented            |
| `HiL_mcu_commands_binary_action`          | Control of binary object states      | _HiL_mcu_commands(.c/.h)_ | ✅ Implemented            |
| `HiL_mcu_commands_binary_status`          | Gets status from object states       | _HiL_mcu_commands(.c/.h)_ | ✅ Implemented            |
| `HiL_mcu_commands_PWM_measure`            | Gets status from "shift enable input"| _HiL_mcu_commands(.c/.h)_ | ✅ Implemented            |
| `HiL_mcu_commands_UART_handler`           | extract stored UART buffer content   | _HiL_mcu_commands(.c/.h)_ | ✅ Implemented            |
| `HiL_mcu_commands_SHT20_control`          | Emulated sensor output control       | _HiL_mcu_commands(.c/.h)_ | 💤 Awaiting Implementation |
| **HiL_controller**                        |                                      |                           |                           |
| `HiL_controller_read_message`             | Communication management             | _HiL_controller(.c/.h)_   | ✅ Implemented            |
| `HiL_controller_send_message`             | Communication management             | _HiL_controller(.c/.h)_   | ✅ Implemented            |
| `HiL_controller_copy_array`               | Retrieve array instruction           | _HiL_controller(.c/.h)_   | ✅ Implemented            |
| **HiL_gateway**                           |                                      |                           |                           |
| `HiL_gateway_transmit_message`            | HiL-server USB message transmission  | _HiL_gateway(.c/.h)_      | ✅ Implemented            |


# 🔍 Detailed Function Description


To be written upon request
<!---

## HiL_mcu_commands(.c/.h)
Includes:<br>
`"main.h"`
`"HiL_config.h"`
`<stdio.h>`

<details> 
<summary>

### `HiL_mcu_commands_potentiometer_emulator` (Potentiometer Emulation)

</summary>

> Location: _HiL_mcu_commands(.c/.h)_

```c
int HiL_mcu_commands_potentiometer_emulator (int desired_output_voltage);
```
**DESCRIPTION** <br>
The MCU shield has a potentiometer that should be used to adjust the brightness of the leds controller by the 74HC595D shift register. The potentiometer can output any value between _0 V_ - _3.3 V_. The potentiometer is connected to a 12-bit ADC. This task emulates the behaviour of the real potentiometer by using a 12-bit DAC on the HiL MCU board. The HiL board will be requested by the server client to produce a certain voltage at the given DAC output, and do so continuously. 

**REQUIREMENTS**
* Default value is 50 percent. 
* The Function should use the HiL_Poti (DAC1) pin on the HiL Board to produce a stable voltage once a change is requested through the `HiL_task_server_controller` task.
* The DAC need to be configured as a 12-bit DAC to properly allow all ADC readings to be verified. 
* Need the HAL_library: `stm32f7xx_hal.h`

**SPECIFIED INPUTS** <br>
```c
int desired_output_voltage
```
usage : Desired output voltage (in percent) 

**SPECIFIED OUTPUT** <br>
returns an integer as a status indicator of the change request <br>
```
0: Request successful
1: Non-specified error
2: Request out of bounds (not 0-100)
```

**ADDITIONAL COMMENTS** 
* Use the `stm32f7xx_hal.h` library for DAC interfacing. 

</details>





<details> 
<summary>

### `HiL_mcu_commands_binary_action` (Switch/Button state control)

</summary>

> Location: _HiL_mcu_commands(.c/.h)_

```c
int HiL_mcu_commands_binary_action (int binary_object, int desired_state);
```
**DESCRIPTION** <br>
This function is used to modify the states of the binary peripherals in the system. It could either be switches or buttons. 
The main functionality of this function is the use of the `stm32f7xx_hal.h` and the `HiL_config.h` file in order to call the correct HAL_WritePin command. 

**REQUIREMENTS**
* Need the HAL_library: `stm32f7xx_hal.h`
* Need the `HiL_config.h` file

**SPECIFIED INPUTS** <br>
```c
int binary_object
```
usage : contain the information of what switch or button that shall be modified.
```c
int desired_state
```
usage : specifies the desired state. <br>
1: ON, 0: OFF. 

**SPECIFIED OUTPUT** <br>
returns an integer as a status indicator of the change request <br>
```
0: Request successful
1: Non-specified error
2: Object not supported
3: Non-valid desired state
```

**ADDITIONAL COMMENTS** <br>
It is important that the HiL_config.h file is properly followed in order to interact with the correct switches and buttons. 
The naming of the switches in code should be the same as the pin naming found in the stm32 .ioc project file. 


</details>



<details> 
<summary>

### `HiL_mcu_commands_binary_status` (Switch/Button state status)

</summary>

> Location: _HiL_mcu_commands(.c/.h)_

```c
int HiL_mcu_commands_binary_status (int binary_object);
```
**DESCRIPTION** <br>
TO BE FILLED


**REQUIREMENTS**
* Need the HAL_library: `stm32f7xx_hal.h`
* Need the `HiL_config.h` file

**SPECIFIED INPUTS** <br>
```c
int binary_object
```
usage : contain the information of what switch or button that shall be modified.

**SPECIFIED OUTPUT** <br>
TO BE FILLED

**ADDITIONAL COMMENTS** <br>
It is important that the HiL_config.h file is properly followed in order to interact with the correct switches and buttons. 
The naming of the switches in code should be the same as the pin naming found in the stm32 .ioc project file. 


</details>




<details> 
<summary>

### `HiL_mcu_commands_SHT20_control` (Temperature/Humidity emulation control)

</summary>

> Location: _HiL_mcu_commands(.c/.h)_

```c
int HiL_mcu_commands_SHT20_control (int state_selection, int desired_state_value);
```
**DESCRIPTION** <br>

**REQUIREMENTS**
* Use of task

**SPECIFIED INPUTS** <br>
```c
int state_selection
```
usage: <br>
Either selects humidity or temperature to be changed. <br>
0: humidity, 1: temperature.


```c
int desired_state_value
```
usage : placeholder for the desired emulated value. 

**SPECIFIED OUTPUT** <br>
returns an integer as a status indicator of the change request <br>
```
 0: Request successful
 1: Non-specified error
 2: Incorrect choice of state (not 0 or 1)
 3: Desired state out-of-bounds for sensor values
```

**ADDITIONAL COMMENTS** 
* The function relies on the [`HiL_task_SHT20_emulator`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/HiL-TASK-OVERVIEW#hil_task_sht20_emulator-temperature--humidity-emulation) task.

</details>









## HiL_controller(.c/.h)
Includes: <br>
`"main.h"`
`"HiL_config.h"`
`<stdio.h>`
`"HiL_gateway.h"`
`"HiL_mcu_commands.h"`

<details> 
<summary>

### `HiL_controller_read_message`

</summary>

> Location: _HiL_controller(.c/.h)_

```c
void HiL_controller_read_message();
```
**DESCRIPTION** <br>
This function get the latest instruction that is sent to the HiL-board, and parses the message. The instructions are first handled by the `HiL_gateway` task and stored in an agreed upon array which the `HiL_controller_read_message` get from the function `HiL_gateway_get_message`.   The parsing is done through case statements where each instruction, which is encoded as an integer array, has corresponding defines that connects every integer to a corresponding parse tree path. These encodings can be found in `Hil_config.h`. Once the instruction has been decoded, the `HiL_controller_read_message` calls functions that deal with currently supported peripherals that are affected by user commands, such as switch states or potentiometer angle.

**REQUIREMENTS**
* Uses switch statement for instruction parsing with `HiL_config.h` define encodings
* If a certain instructions is not supported, this should be sent back to the HiL_board 

**SPECIFIED INPUTS** <br>
None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None

</details>


<details> 
<summary>

### `HiL_controller_send_message`

</summary>

> Location: _HiL_controller(.c/.h)_

```c
void HiL_controller_send_message();
```
**DESCRIPTION** <br>
Once the `HiL_controller_read_input` function has identified that information is requested from the board to the server client, this function handle the encoding of the message. Later the `HiL_gateway_transmit_message` function interfaces with the communication link back to the client. 

**REQUIREMENTS** <br>
None

**SPECIFIED INPUTS** <br>
None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None

</details>





## HiL_gateway(.c/.h)
Includes:<br>
`"main.h"`
`"HiL_config.h"`
`<stdio.h>`

<details> 
<summary>

### `HiL_gateway_get_message`

</summary>

> Location: _HiL_gateway(.c/.h)_

```c
int* HiL_gateway_get_message();
```
**DESCRIPTION** <br>
The function will make sure that the caller of the function get the next message in the gateway_receive_buffer, independent of what communication strategy is used. 

**REQUIREMENTS**
* Integration with the gateway_recieve_buffer array that will contain messages for the `HiL_controller_read_message` fucntion. 
* If no message available, a agreed upon strategy should be in place to handle this issue. 

**SPECIFIED INPUTS** <br>
None

**SPECIFIED OUTPUT** <br>
Returns an int pointer that supply the caller to an array element from where the next message should be read. <br>
If no additional message is available, the function shall return the NULL-pointer.

**ADDITIONAL COMMENTS** <br>
None

</details>



<details> 
<summary>

### `HiL_gateway_transmit_message`

</summary>

> Location: _HiL_gateway(.c/.h)_

```c
void HiL_gateway_transmit_message();
```
**DESCRIPTION** <br>
blank

**REQUIREMENTS**
* blank

**SPECIFIED INPUTS** <br>
None

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None

</details>

--->


