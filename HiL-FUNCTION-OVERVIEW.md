# 📖 Summary of Functions

**The following functions exists as of today:** 
|  `Function Name`                          | **Function Use**           | _**Location**_            | 
|-------------------------------------------|----------------------------|---------------------------|
| **HiL_mcu_commands**                      |                            |                           |
| `HiL_mcu_commands_potentiometer_emulator` | Potentiometer Emulation    | _HiL_mcu_commands(.c/.h)_ |
| **HiL_controller**                        |                            |                           |
| `HiL_controller_read_message`             | communication management   | _HiL_controller(.c/.h)_   |
| `HiL_controller_send_message`             | communication management   | _HiL_controller(.c/.h)_   |
| `HiL_controller_copy_array`               | retrieve array instruction | _HiL_controller(.c/.h)_   |
| **HiL_gateway**                           |                            |                           |


# 🔍 Detailed Function Description

## HiL_mcu_commands(.c/.h)

<details> 
<summary>

### `HiL_mcu_commands_potentiometer_emulator` (Potentiometer Emulation)

</summary>

Location: _HiL_mcu_commands(.c/.h)_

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
* _**desired_output_voltage**_: <br>
Type: Integer <br> 
Function: Desired output voltage (in percent) 

**SPECIFIED OUTPUT**
* returns an integer as a status indicator of the change request <br>

 0: Request successful <br>
-1: Request out of bounds (not 0-100) <br>
-2: Any other error (may be updated in the future)  


**ADDITIONAL COMMENTS** 
* Use the `stm32f7xx_hal.h` library for DAC interfacing. 

</details>

