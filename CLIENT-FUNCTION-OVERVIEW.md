# 📖 Summary of Functions

**The following functions exists as of today:** 
|  `Function Name`                              | **Function Use**                | _**Location**_                | **Status**                |
|-----------------------------------------------|---------------------------------|-------------------------------|-----------------------|
| [**RobotFrameworkLib.py**](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/RobotFrameworkLib.py)          | | | |
| **`open_server`**                             | establish server connection     | _RobotFrameworkLib.py_        |  ✅ Functional        |
| **`close_server`**                            | terminate server connection     | _RobotFrameworkLib.py_        |  ✅ Functional        |
| **`turn_on`**                                 | turn on instruction             | _RobotFrameworkLib.py_        |  ✅ Functional        |
| **`turn_off`**                                | turn off instruction            | _RobotFrameworkLib.py_        |  ✅ Functional        |
| **`wait`**                                    | wait instruction                | _RobotFrameworkLib.py_        |  ✅ Functional        |
| **`push`**                                    | push instruction                | _RobotFrameworkLib.py_        |  ✅ Functional        |
| **`tune`**                                    | analog output instruction       | _RobotFrameworkLib.py_        |  ✅ Functional        |
| **`set_temperature`**                         | set temperature instruction     | _RobotFrameworkLib.py_        |  Not Server Supported |
| **`set_humidity`**                            | set humidity instruction        | _RobotFrameworkLib.py_        |  Not Server Supported |
| **`check_if`**                                | expected vs actual value compare| _RobotFrameworkLib.py_        |  ✅ Functional        |
| **`check_logic_expression`**                  | Combinatorial logic analyser    | _RobotFrameworkLib.py_        |  In Beta             |
| **`read_UART`**                               | logs UART buffer                | _RobotFrameworkLib.py_        |  ✅ Functional        |
| **`view_display`**                            | log display content             | _RobotFrameworkLib.py_        |  To be implemented    |
| [**HiL_client.py**](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_client.py)                        | | | |
| **Miscellaneous Functions**                   | | | |
| **`HiL_client_DAC_conversion`**               | DAC bit conversion              | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_SHT20_humidity_conversion`**    | SHT20 humidity conversion       | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_SHT20_temperature_conversion`** | SHT20 temperature conversion    | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_transaction`**                  | Transmit & receive management   | _HiL_client.py_               |  ✅ Functional        |
| **Miscellaneous Instructions**                | | | |
| **`HiL_client_setup_server_instruction`**     | Establish Server Communication  | _HiL_client.py_               |  ✅ Functional        |
| **Atomic Instructions**                       | | | |
| **`HiL_client_turn_on_instruction`**          | turns on binary object          | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_turn_off_instruction`**         | turns off binary object         | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_wait_instruction`**             | Delays further client action    | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_tune_instruction`**             | potentiometer control           | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_set_temperature_instruction`**  | SHT20 temperature selection     | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_set_humidity_instruction`**     | SHT20 humidity selection        | _HiL_client.py_               |  ✅ Functional        |
| **Abstracted Instructions**                   | | | |
| **`HiL_client_push_instruction`**             | time based activation           | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_read_shift_register_instruction`** | Obtains traffic light state  | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_check_if_instruction`**         | server data comparison handler  | _HiL_client.py_               |  ✅ Functional        |
| **`HiL_client_read_uart_instruction`**        | Obtains UART buffer content     | _HiL_client.py_               |  ✅ Functional        |
| [**HiL_client_communication.py**](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_client_communication.py)| | | |
| **`HiL_client_communication_serial_port`**| establishes USB link            | _HiL_client_communication.py_ | ✅ Functional              |
| **`HiL_client_communication_encode`**     | Encode message for transmission | _HiL_client_communication.py_ | ✅ Functional              |
| **`HiL_client_communication_decode`**     | Decode received message         | _HiL_client_communication.py_ | ✅ Functional              |
| **`HiL_client_communication_transmit`**   | transmit message                | _HiL_client_communication.py_ | ✅ Functional              |
| **`HiL_client_communication_recieve`**    | receive  message                | _HiL_client_communication.py_ | ✅ Functional              |

# 🔍 Detailed Function Description

## [**RobotFrameworkLib.py**](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/RobotFrameworkLib.py)
**Includes** <br>
`HiL_client.py`
`HiL_client_communication.py`
`HiL_config`

See [the general template function](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/CLIENT#method-format-guideline) for further details.


## [**HiL_client.py**](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_client.py)
**Includes** <br>
`time`
`HiL_config.py`
`HiL_client_communication.py`


### Miscellaneous Functions

<details> 
<summary>

`HiL_client_DAC_conversion`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_DAC_conversion(decimal_string, conversion_type = "encode"):
    
	
	decimal_value = float(decimal_string)
	bit_value     = int ( round(2**ADC_RESOLUTION*(decimal_value)/ADC_REFERENCE) )
	
	if conversion_type == "decode":
		return bit_value

	elif conversion_type == "encode":

		int_upper = (bit_value >> 8) & 0xff
		int_lower =        bit_value & 0xff

		if DEBUG_L:
			print("Your value will be rounded.")
			print(bit_value)

		return [int_lower,int_upper]
```
**DESCRIPTION** <br>
This function works as an "Analog to Digital Converter" for the potentiometer in Python client. To match the 12-bit ADC on the board, the aimed voltage (a decimal string from the Robot Framework side) should also be transferred into a 12-bit value. Restricted by the USB communication protocol, only 8 bits can be transferred at one time. Therefore, we use two integers (16 bits) to represent this 12-bit ADC value. 

In this function, the decimal value will first be quantized to 2^ADC_RESOLUTION (12) levels with regard to the ADC_REFERENCE (3.3) for the potentiometer. Then this generated bit value will be presented in 2 integers. The first integer (8 bits) presents the lower part of this bit value, and the second integer (8 bits) presents the upper part of this bit value.

**REQUIREMENTS** <br>
* Need the `HiL_config.py` file for peripheral configuration

**SPECIFIED INPUTS** <br>
```Python
decimal_string
```
usage : This input is split from a string that is written in a standard format.

```Python
conversion_type
```
usage : this variable can either be "encode" or "decode", and specifies if the returned value from the function 
should be the encoded variant of the generated DAC value, or if the 16-bit value should be returned as it is. 


**SPECIFIED OUTPUT** <br>
[int_lower,int_upper] (for encoded version) <br>
or <br> 
bit_value (for decoded version) 

**ADDITIONAL COMMENTS** <br>
* The output of this function will be rounded to an integer value.

</details>




<details> 
<summary>

`HiL_client_SHT20_humidity_conversion`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_SHT20_humidity_conversion(decimal_string):

	# RH = -6 + 125 * S_RH/(2**16)	

	decimal_value = float(decimal_string)

	bit_value = int ( round( (decimal_value + 6)*(2**16) / 125 ) )

	int_upper = (bit_value >> 8) & 0xff
	int_lower = bit_value & 0xff

	if DEBUG_L:
		print("Your value will be rounded.")
		print(bit_value)

	return [int_lower,int_upper]
```
**DESCRIPTION** <br>
The function serve the purpose of converting a given humidity value in a decimal form into the conversion strategy defined in the [SHT20 data sheet](https://www.mouser.se/datasheet/2/682/Sensirion_Datasheet_Humidity_Sensor_SHT20-3051661.pdf). In order to send the data one byte at the time, the generated integer is split up into two 8-bit integer values. 

**REQUIREMENTS** <br>
* None

**SPECIFIED INPUTS** <br>
```Python
decimal_string
```
usage : A string that is going to be converted to a float. This float is then converted into integers according to the specified data sheet format. 

**SPECIFIED OUTPUT** <br>
[int_lower,int_upper]

**ADDITIONAL COMMENTS** <br>
* The output of this function will be rounded to an integer value.

</details>




<details> 
<summary>

`HiL_client_SHT20_temperature_conversion`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_SHT20_temperature_conversion(decimal_string):

	# T = -46.85 + 175.72 * S_t/(2**16)
	
	decimal_value = float(decimal_string)
	bit_value = int ( round( (decimal_value + 46.85)*(2**16) / 175.72 ) )

	int_upper = (bit_value >> 8) & 0xff
	int_lower = bit_value & 0xff

	if DEBUG_L:
		print("Your value will be rounded.")
		print(bit_value)

	return [int_lower,int_upper]

```
**DESCRIPTION** <br>
The function serve the purpose of converting a given temperature value in a decimal form into the conversion strategy defined in the [SHT20 data sheet](https://www.mouser.se/datasheet/2/682/Sensirion_Datasheet_Humidity_Sensor_SHT20-3051661.pdf). In order to send the data one byte at the time, the generated integer is split up into two 8-bit integer values. 

**REQUIREMENTS** <br>
* None

**SPECIFIED INPUTS** <br>
```Python
decimal_string
```
usage : A string that is going to be converted to a float. This float is then converted into integers according to the specified data sheet format. 

**SPECIFIED OUTPUT** <br>
[int_lower,int_upper] 

**ADDITIONAL COMMENTS** <br>
* The output of this function will be rounded to an integer value.

</details>

<details> 
<summary>

`HiL_client_transaction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_transaction(instrucion_string):

	encoded_message = HiL_client_communication.HiL_client_communication_encode(instrucion_string)
	HiL_client_communication.HiL_client_communication_transmit(encoded_message)

	recieved_message_array = HiL_client_communication.HiL_client_communication_receive()
	transaction_status = HiL_client_communication.HiL_client_communication_decode(recieved_message_array)

	if DEBUG_L:
		print(instrucion_string)
		print(encoded_message)
		print(recieved_message_array)

	return transaction_status
```

For details: see [transaction interface section of the client overview page](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/CLIENT#transaction-interface)

</details>





### Miscellaneous Instructions

<details> 
<summary>

 `HiL_client_setup_server_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_setup_server_instruction(enable):
	HiL_client_communication.HiL_client_communication_serial_port(enable)
```
**DESCRIPTION** <br>
This function make sure that the user can turn on or turn off the communication link between the server and client. It uses the boolean variable `enable` to either tell the client to establish, or terminate, communication via the HiL_client_communication_serial_port function in the HiL_client_communication.py module. This function needs to be called before any communication can take place with the Server.

**REQUIREMENTS** <br>
* Requires the [**HiL_client_communication.py**](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_client_communication.py) file

**SPECIFIED INPUTS** <br>
```Python
enable
```
usage : boolean variable, True = enable the communication link. 

**SPECIFIED OUTPUT** <br>
None<br>

**ADDITIONAL COMMENTS** <br>
None 

</details>





### Atomic Instructions

<details> 
<summary>

 `HiL_client_turn_on_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_turn_on_instruction(binary_object):

python_instruction = "CONTROLLER_REQUEST_ACTUATE " + binary_object + " ON"
	encoded_message = HiL_client_communication.HiL_client_communication_encode(python_instruction)
	
	if DEBUG_L:
		print(python_instruction)
		print(encoded_message)
```
**DESCRIPTION** <br>
This function is designed to generate an encoded message for turning on binary objects. Using the input object, one readable Python instruction will be generated in the form of `"CONTROLLER_REQUEST_ACTUATE " + binary_object + " ON"`. This instruction will be further encoded using `HiL_client_communication_encode()` from `HiL_client_communication.py`. 

**REQUIREMENTS** <br>
* Requires the `HiL_client_communication.py` file

**SPECIFIED INPUTS** <br>
```Python
binary_object
```
usage : It should belong to `BINARY_OBJECTS` in `HiL_config.py`

**SPECIFIED OUTPUT** <br>
None<br>
*If debug mode is on, then both the Python instruction and the encoded message will be printed out.

**ADDITIONAL COMMENTS** <br>
None 

</details>




<details> 
<summary>

 `HiL_client_turn_off_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_turn_off_instruction(instruction):

	python_instruction = "CONTROLLER_REQUEST_ACTUATE " + binary_object + " OFF"
	encoded_message = HiL_client_communication.HiL_client_communication_encode(python_instruction)

	if DEBUG_L:
		print(python_instruction)
		print(encoded_message)
```
**DESCRIPTION** <br>
This function is designed to generate an encoded message for turning off binary objects. Using the input object, one readable Python instruction will be generated in the form of `"CONTROLLER_REQUEST_ACTUATE " + binary_object + " OFF"`. This instruction will be further encoded using `HiL_client_communication_encode()` from `HiL_client_communication.py`. 

**REQUIREMENTS** <br>
* Requires the `HiL_client_communication.py` file

**SPECIFIED INPUTS** <br>
```Python
binary_object
```
usage : It should belong to `BINARY_OBJECTS` in `HiL_config.py`

**SPECIFIED OUTPUT** <br>
None<br>
*If debug mode is on, then both the Python instruction and the encoded message will be printed out.

**ADDITIONAL COMMENTS** <br>
None 


</details>



<details> 
<summary>

 `HiL_client_wait_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_wait_instruction(string_list):

	wait_time  = float(string_list[0])
	time_unit  = string_list[1]

	sleep_time = wait_time / (TIME_UNITS[time_unit])
	time.sleep(sleep_time)
```
**DESCRIPTION** <br>
This function pauses the operation of the client for a given amount of time. This operation could be used if a time dependent state transition is occurring on the server side on the system, and that the client has to wait for this transition to take place before any additional instructions are sent to the server. The input string `string_list` is unpacked and the first element represent the quantity in an unspecified unit, and the second element of the list represent the time unit. The supported time units can be found as a dictionary (TIME_UNITS) in the `HiL_config.py` file.

**REQUIREMENTS** <br>
* Requires the `HiL_config.py` file for user defined time formats
* Requires the python `time` module to function. 


**SPECIFIED INPUTS** <br>
```Python
string_list
```
usage : A list of strings used to get the desired waiting time. 


**SPECIFIED OUTPUT** <br>
None<br>

**ADDITIONAL COMMENTS** <br>
None 

</details>









<details> 
<summary>

 `HiL_client_tune_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_tune_instruction(string_list):

	controller_object = string_list[0]
	decimal_value     = float(string_list[2])
	split_integer     = [str(i) for i in HiL_client_DAC_conversion(decimal_value)]

	python_instruction = "CONTROLLER_REQUEST_POTENTIOMETER {} {} {}".format(controller_object,split_integer[0],split_integer[1])
	return HiL_client_transaction(python_instruction)
```
**DESCRIPTION** <br>
This function is designed to generate an encoded message for tuning the potentiometer. The aimed object (`controller_object`) and encoded aimed value for the potentiometer (`split_integer`, 2-byte long) will be generated from the input string list and the `HiL_client_DAC_conversion` function. Using this information, one readable Python message will be generated. This message will be further encoded using `HiL_client_communication_encode` function from `HiL_client_communication.py`.

**REQUIREMENTS** <br>
* Requires the `HiL_client_communication.py` file

**SPECIFIED INPUTS** <br>
```Python
string_list
```
usage : 
* It should be a string written based on a standard format.
* `string_list[0]` should belong to `POT_OBJECTS` in `HiL_config.py`

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None

</details>

<details> 
<summary>

 `HiL_client_set_temperature_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_set_temperature_instruction(string_list):

	controller_object = string_list[1]
	decimal_value     = float(string_list[3])
	split_integer     = [str(i) for i in HiL_client_SHT20_temperature_conversion(decimal_value)]

	python_instruction = "CONTROLLER_REQUEST_SHT20 {} {} {}".format(controller_object,split_integer[0],split_integer[1])
	return HiL_client_transaction(python_instruction)
```
**DESCRIPTION** <br>
This function is designed to generate an encoded message for setting the value for the temperature sensor on SHT20. <br>
The aimed object (`controller_object`) and encoded aimed value for the temperature sensor on SHT20 (`split_integer`, 2-byte long) will be generated from the input string list and the `HiL_client_SHT20_temperature_conversion` function. Using this information, one message will be generated. This instruction will be further encoded using `HiL_client_communication_encode` function from `HiL_client_communication.py`.

**REQUIREMENTS** <br>
* Requires the `HiL_client_communication.py` file

**SPECIFIED INPUTS** <br>
```Python
string_list
```
usage : 
* It should be a string written based on a standard format.
* `string_list[0]` should belong to `SHT20_OBJECTS` in `HiL_config.py`

**SPECIFIED OUTPUT** <br>
None<br>

**ADDITIONAL COMMENTS** <br>
None
</details>




<details> 
<summary>

 `HiL_client_set_humidity_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_set_humidity_instruction(string_list):

	controller_object = string_list[1]
	decimal_value     = float(string_list[3])
	split_integer     = [str(i) for i in HiL_client_SHT20_humidity_conversion(decimal_value)]

	python_instruction = "CONTROLLER_REQUEST_SHT20 {} {} {}".format(controller_object,split_integer[0],split_integer[1])
	return HiL_client_transaction(python_instruction)
```
**DESCRIPTION** <br>
This function is designed to generate an encoded message for setting the value for the humidity sensor on SHT20. <br>
The aimed object (`controller_object`) and encoded aimed value for the humidity sensor on SHT20 (`split_integer`, 2-byte long) will be generated from the input string list and the `HiL_client_SHT20_humidity_conversion` function. Using this information, one message will be generated. This instruction will be further encoded using `HiL_client_communication_encode` function from `HiL_client_communication.py`.

**REQUIREMENTS** <br>
* Requires the `HiL_client_communication.py` file

**SPECIFIED INPUTS** <br>
```Python
string_list
```
usage : 
* It should be a string written based on a standard format.
* `string_list[0]` should belong to `SHT20_OBJECTS` in `HiL_config.py`

**SPECIFIED OUTPUT** <br>
None<br>

**ADDITIONAL COMMENTS** <br>
None

</details>


### Abstracted Instructions

<details> 
<summary>

 `HiL_client_push_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_push_instruction(string_list):

	binary_object      = string_list[0]
	inital_logic_value = string_list[1]
	wait_time          = float(string_list[3])
	time_unit          = string_list[4]

	if inital_logic_value == "high":
		transaction_status = HiL_client_turn_on_instruction(binary_object)
	else: 
		transaction_status = HiL_client_turn_off_instruction(binary_object)

	if transaction_status is not OK:
		return transaction_status # something bad happened, return error code


	print("Pushing {} {} for {} {}...".format(binary_object, inital_logic_value, wait_time, time_unit))
	sleep_time = wait_time / (TIME_UNITS[time_unit])
	time.sleep(sleep_time)


	if inital_logic_value == "high":
		transaction_status = HiL_client_turn_off_instruction(binary_object)
	else: 
		transaction_status = HiL_client_turn_on_instruction(binary_object)
	
	
	return transaction_status
```
**DESCRIPTION** <br>
This function is designed to generate an encoded message for pushing binary objects active high for a certain time. Unlike `HiL_client_turn_on_instruction` and `HiL_client_turn_off_instruction`, this function is more complex by combining these two functions. Information including `binary_object`, `wait_time`, and `time_unit` will be extracted from the input list. This binary object will be turned on using `HiL_client_turn_on_instruction`, sleep for a defined time interval, and be turned off using `HiL_client_turn_off_instruction`. In addition to specifying a particular button, the "on" state can be defined as either high or low via the `inital_logic_value` input parameter. 

**REQUIREMENTS** <br>
* Requires the `HiL_client_communication.py` file
* Requires the `time` library

**SPECIFIED INPUTS** <br>
```Python
string_list
```
usage : 
* It should be a string written based on a standard format.

**SPECIFIED OUTPUT** <br>
None<br>
*The waiting time between turning on and off functions will be printed out.

**ADDITIONAL COMMENTS** <br>
None 

</details>







<details> 
<summary>

 `HiL_client_read_shift_register_instruction`

</summary>

> Location: _HiL_client.py_

```Python
def HiL_client_read_shift_register_instruction(controller_object):

	object_group = CONTROLLER_OBJECTS[controller_object].object_get_group

	received_shift_register_state = 0 # every bit, starting from 0 represent a led 

	for frame_index in range(2):
	
		python_instruction = "CONTROLLER_REQUEST_GET {} {}".format(object_group,frame_index) #zero indicates reset pointer
		print(python_instruction) 
		reply = HiL_client_transaction(python_instruction)

		print(bin(reply))

		transaction_status = (reply >> 12) & 0xff # status code embedded in last 4 bits
		received_frame = (reply & 0x1ff) # extract 9 led state from frame

		if (transaction_status != 0):
			return transaction_status, -1

		received_shift_register_state += (received_frame << frame_index*9)


	if (CONTROLLER_OBJECTS[controller_object].object_value != 100):
		index_to_extract = CONTROLLER_OBJECTS[controller_object].object_value

		if (received_shift_register_state & index_to_extract) == index_to_extract:
			controller_object_state = bin(1) 
		else:
			controller_object_state = bin(0)

	else:
		controller_object_state = bin(received_shift_register_state)

	return transaction_status, controller_object_state
```
**DESCRIPTION** <br>

**REQUIREMENTS** <br>

**SPECIFIED INPUTS** <br>
```Python
```
usage : 
* 

**SPECIFIED OUTPUT** <br>
None<br>

**ADDITIONAL COMMENTS** <br>
None 

</details>




<details> 
<summary>

 `HiL_client_check_if_instruction `

</summary>

> Location: _HiL_client.py_

```Python

```
**DESCRIPTION** <br>

**REQUIREMENTS** <br>

**SPECIFIED INPUTS** <br>
```Python
```
usage : 
* 

**SPECIFIED OUTPUT** <br>
None<br>

**ADDITIONAL COMMENTS** <br>
None 

</details>


<details> 
<summary>

 `HiL_client_read_uart_instruction`

</summary>

> Location: _HiL_client.py_

```Python

```
**DESCRIPTION** <br>

**REQUIREMENTS** <br>

**SPECIFIED INPUTS** <br>
```Python
```
usage : 
* 

**SPECIFIED OUTPUT** <br>
None<br>

**ADDITIONAL COMMENTS** <br>
None 

</details>





## [**HiL_client_communication.py**](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_client_communication.py)
**Includes** <br>
`HiL_config.py`
`serial`

<details> 
<summary>

 `HiL_client_communication_serial_port`

</summary>

> Location: _HiL_client_communication.py_

```Python
def HiL_client_communication_serial_port(enable):
    
    if (enable):
        try:
            ports=serial.tools.list_ports.comports()
            #COM_PORT = "COM6"
            for port, desc, hwid in sorted(ports):
                if desc == "STM32 Virtual Port":
                    print("COM PORT: {} used".format(port))
                    COM_PORT = port

            global HiL_serial_link
            HiL_serial_link = serial.Serial(COM_PORT, USB_BAUD_RATE, timeout=0.5)
            if HiL_serial_link.isOpen():
                print("serial port opened")
            
        except Exception as exc:
            raise Exception("Couldn't connect to server, check connection")

    else:
        
        try:
            HiL_serial_link.close()
            if not HiL_serial_link.isOpen():
                print("Serial port is closed")
        
        except Exception as exc:
            raise
```
**DESCRIPTION** <br>
When this function is called, the client tries to automatically connect itself to the HiL-server via a USB link by looking for the 
device descriptor: "STM32 Virtual Port". If this attempt is failed, it will default itself to connect to the COM PORT specified in the [HiL_config.py](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_config.py) file. The baudrate and allowed timeout for the communication is also set in this function call, and is imported from the configuration file. If the function fails at connecting the server and client together, this result in a fail in the Robot Framework test case and the test session is terminated. To free the server from the client, the enable variable that is the input to the function can be assigned the value False or 0 to disconnect the communication link. 

**REQUIREMENTS** <br>
This function is dependent on the [`Serial`](https://pyserial.readthedocs.io/en/latest/pyserial.html#overview) imported library.

**SPECIFIED INPUTS** <br>
```Python
enable
```
usage : A boolean variable to decide to either close or open the USB communication link. 

**SPECIFIED OUTPUT** <br>
None

**ADDITIONAL COMMENTS** <br>
None 

</details>









<details> 
<summary>

 `HiL_client_communication_encode`

</summary>

> Location: _HiL_client_communication.py_

```Python
def HiL_client_communication_encode(message):
    
    string_list = message.split(" ")
    
    controller_request = CONTROLLER_REQUEST[string_list[0]]
    controller_object  = CONTROLLER_OBJECTS[string_list[1]].object_value

    if   string_list[2] in CONTROLLER_ACTIONS:
        controller_action1 = CONTROLLER_ACTIONS[string_list[2]]

    elif string_list[2] in CONTROLLER_OBJECTS:
        controller_action1 = CONTROLLER_OBJECTS[string_list[2]].object_value

    else:
        controller_action1 = int(string_list[2])

    if len(string_list) != 4:  # in case last byte not used
        controller_action2 = 0 # dummy byte
    
    elif string_list[3] in CONTROLLER_ACTIONS:
        controller_action2 = CONTROLLER_ACTIONS[string_list[3]]
    
    else:
        controller_action2 = int(string_list[3])
    
    return [controller_request, controller_object, controller_action1, controller_action2]
```
**DESCRIPTION** <br>
This function take an instruction and convert it to an integer array according to the keywords found in the `HiL_config.py` file. 
All messages are converted into 4 bytes of data sent from the HiL_client to the HiL_board. As described in the [`CLIENT SERVER COMMUNICATION`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/Client-Server-Communication-Flow#-message-transaction-definitions) page, the message follows a standard such that all current and future messages are using the same format. 

**REQUIREMENTS** <br>
Must follow the [`Client Server Communication Flow`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/Client-Server-Communication-Flow#-message-transaction-definitions) specification

**SPECIFIED INPUTS** <br>
```Python
message
```
usage : A string containing the message to be sent to the HiL server, which is in the intermediate message format found in the [Client Server Communication Flow](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/Client-Server-Communication-Flow) wiki page.

**SPECIFIED OUTPUT** <br>
A 4-byte integer array containing the encoded message.

**ADDITIONAL COMMENTS** <br>
None 

</details>



<details> 
<summary>

 `HiL_client_communication_decode`

</summary>

> Location: _HiL_client_communication.py_

```Python
def HiL_client_communication_decode(recieved_message_array):

    try:
        value1 = recieved_message_array[0] #LSB
        value2 = recieved_message_array[1] #MSB

        return (value2 << 8) + value1
        
    except Exception as e:
        raise Exception("Client: Communication interrupted, check connection to server")
```
**DESCRIPTION** <br>
This function take the received array from the HiL_server. The array consists of two bytes that are going to be added together by forming a 16-bit value where the first element is the lower 8 bits and the second element contain the upper 8 bits. If the time for receiving a value from the server exceed the value specified in the `HiL_client_communication_serial_port` function, the function will throw an exception and terminate the test due to timeout. 

**REQUIREMENTS** <br>
None

**SPECIFIED INPUTS** <br>
```Python
recieved_message_array
```
usage : 2-byte integer array. 

**SPECIFIED OUTPUT** <br>
A 16-bit value that is created by the two array elements

**ADDITIONAL COMMENTS** <br>
None 

</details>




<details> 
<summary>

 `HiL_client_communication_transmit`

</summary>

> Location: _HiL_client_communication.py_

```Python
def HiL_client_communication_transmit(encoded_message):
    
    try:
        HiL_serial_link.reset_input_buffer()
        HiL_serial_link.write(bytes(encoded_message))
            
    except Exception as exc:
        raise
```
**DESCRIPTION** <br>
This function take the encoded array that is supplied from the `HiL_client_encode` function and transmit it with the chosen communication link. The array consists of four bytes that will later be decoded in the HiL-server. 

**REQUIREMENTS** <br>
Element 0 of the array is sent first. 

**SPECIFIED INPUTS** <br>
```Python
encoded_message
```
usage : 4-byte integer array. 

**SPECIFIED OUTPUT** <br>
None 

**ADDITIONAL COMMENTS** <br>
None 

</details>




<details> 
<summary>

 `HiL_client_communication_recieve`

</summary>

> Location: _HiL_client_communication.py_

```Python
def HiL_client_communication_receive():
    try:
        recieved_message_array = list(HiL_serial_link.read(size=2))
        return recieved_message_array
            
    except Exception as exc:
        raise Exception("Client: Communication interrupted, check connection to server")
```
**DESCRIPTION** <br>
After the `HiL_client_communication_transmit` has been executed, this function make sure that the expected response from the HiL-server gets captured over the selected communication link and supplied to the client as a 2-byte integer array. The function will throw an exception and terminate the test due to timeout if no value is received within the time limit specified in the `HiL_client_communication_serial_port` function. 

**REQUIREMENTS** <br>
None 

**SPECIFIED INPUTS** <br>
None

**SPECIFIED OUTPUT** <br>
A 2-byte integer array where element 0 is the first byte that was received.

**ADDITIONAL COMMENTS** <br>
None 

</details>

