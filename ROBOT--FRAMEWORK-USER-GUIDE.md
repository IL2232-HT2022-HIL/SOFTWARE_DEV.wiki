Robot Framework is a tool that can be utilised to perform pre-defined test
instructions, which are called keywords in Robot Framework, for any particular application it
interfaces with. In this particular application, it was chosen to be the primary interface to the
whole test system which will let users of the HiL-system to write easy to understand instructions to be carried out by the platform. 



# File Structure

The user of the HiL-platform creates a .Robot file that contains a set of test cases. This file,
which will be what the user of the system interacts with, is designed to be simplistic and
lightweight in order to be user-friendly. It is not expected that a user would require to modify
any other file of this project, as long as all desired functionalities are supported. An example of
a template .robot-file can be seen below:

```robot
*** Settings ***
Library           RobotFrameworkLib.py

*** Variables ***

*** Test Cases ***

A Test
	an instruction    instruction argument
```

In order to link the .Robot file with the HiL-system, the self-developed library [`RobotFrameworkLib.py`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/RobotFrameworkLib.py) is imported in the `***Settings***` section of the 
file according to the code above. Once this file is imported, a user can start to write instructions in the `***Test Cases***` section.

The Robot Framework test cases let the user separate a test into multiple cases, each of
which is independent of each other. For example, if a user of the HiL-system is tasked to
validate a Design-under-test with two distinct functionalities, such as a button response or
a communication link validation test, two test cases can be defined in such a way that the
test outcome of one tested functionality would not affect the outcome of the other tested
functionality. An example of such division can be seen below:

```robot
*** Test Cases ***
A Test
	an instruction    instruction argument

Another Test
	an instruction    instruction argument

```


The instructions are implemented to mimic what could have been found in a test protocol for an
operator to conduct. The purpose of this is to enhance the usability of the system and simplify
the process of translating test protocols to the system standard, which was previously done
manually. The instructions are executed sequentially and the test case is by default terminated
once the test is completed successfully or if an instruction fails. This could, for example,
happen if a particular expected value does not match the response received from the system.
After completing the execution for the selected test case, Robot Framework will automatically
generate a report and log in XML format, which can be referred to find out the possible error in
the system under test.

The instructions to the HiL-system consist of two parts: the instruction keyword, followed by
the instruction input. The built-in functionality in Robot Framework demand that four spaces
are inserted between the keyword and the keyword argument, as shown in the line of code
below:

> an instruction/..../*instruction argument*

The keyword will automatically trigger functionality imported from the previously mentioned
[`RobotFrameworkLib.py`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/RobotFrameworkLib.py) file. How this input is later mapped to the HiL-client is further explained in the [CLIENT](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/wiki/CLIENT) page


# 🔑 Supported Keywords

For the development of the HiL-system for verification of the IS1300 course lab, 12 different keywords were implemented to fulfil the test requirements found in the system specification:
* `turn on`
* `turn off`
* `push` 
* `tune` 
* `set temperature`
* `set humidity` 
* `wait` 
* `check if` 
* `Read UART`
* `check logic expression`
* `open server`
* `close server`


## `Open Server` & `Close Server`
In order to establish the required USB link with the HiL-server, the `open server` command
is called from the test case. This command will automatically identify if the HiL-server is
online and connected to the client platform. After all tests are conducted, the `close server`
can be called to close the opened session with the hardware.

An example of how these commands can be seen below:

```Robot
*** Test Cases ***

Initialisation Attempt
    open server
    an instruction         instruction argument
    another instruction    instruction argument

A Test
    an instruction    instruction argument

Last Test
    an instruction    instruction argument
    close server


```

If the HiL-Client cannot establish contact with the HiL-Server, Robot framework will report this back to its user and provide why the connection attempt failed.



## `Turn on` & `Turn off`

The instructions are used to turn on or turn off an object with two states, like a switch
or button. The instruction takes one argument, which is the object that is desired to be
changed.

To change the object to its activated state, `turn on` can be used as seen below:

```Robot
turn on    *binary object to be turned on*
```

To change the object to its deactivated state, `turn off` is used:

```Robot
turn off    *binary object to be turned off*
```


## `Push`

In addition to the `turn on` and `turn off` instructions, an instruction to actuate a binary
object for a certain time is supported.

The instruction expects its argument to be in the format shown below:
```Robot
push    *button/switch* for *time* *time unit*
```

The time argument can be either integers or decimal numbers, while the time unit can be
in the following formats: _second_, _seconds_, _millisecond_ , _milliseconds_. If additional time
units would be required, this could be modified in the imported [`HiL_config.py`](https://github.com/IL2232-HT2022-HIL/SOFTWARE_DEV/blob/main/Client-code/HiL_config.py) file.

Some examples of the push command can be seen below:
```Robot
push    SW8 for 1 second
```
```Robot
push    TL1_Car for 50 milliseconds
```


## `wait`

If one may need to wait a certain amount of time until a future event has occurred, the
`wait` command can be used. The instruction has the following format:

```Robot
wait    for *time* *time unit*
```


## `tune`

The instruction is used to emulate a potentiometer output by providing the instruction
with a desired certain voltage value in Volts (V). The format of the instruction is the
following:

```Robot
tune    *Potentiometer name* to *desired output voltage*
```

An example of how this instruction may be used:

```Robot
tune    Poti to 1.5
```

## `set temperature` & `set humidity`

The set temperature and set humidity commands are used to change the emulated
values of the SHT20 sensor that are generated by the HiL-board. The command uses
the following format:

```Robot
set    temperature/humidity to *decimal value*
```

## `read UART`

The `read UART` instruction will retrieve the latest received UART string captured by the
HiL-server and will log its content in the generated log files of Robot Framework. If no
data are available, the HiL-server will return the string “Default”

To use this command, simply write the following line:
```Robot
read UART
```


## `check if`

The check if command is the primary source of information gathering from the HiL-server. 
As the name suggests, this instruction lets a user of the HiL-platform find the state
of a particular object of interest. The general format of this instruction is the following:

```Robot
check if    *object* is/are *expected value*
```

The following objects are supported as of today:
* UART string comparison
* PWM measurement (from shift register enable signal)
* Traffic Light States (IS1300 specific)
* Binary values


Once the instruction has been executed, the response from the HiL-server will be
compared with the expected value. If the response matches what was anticipated, the
instruction will pass. However, if the response is not what was expected, the system will
fail the instruction line and show what was received, and what was expected.


In the table below, a summary of all `check if` arguments that are available can be found:

|  *INSTRUCTION TYPE*                    | *SUPPORTED ARGUMENTS*           | *EXPECTED RESPONSE*                  |
|----------------------------------------|---------------------------------|--------------------------------------|
| UART                                   | A string (max 128 bytes)        | A string (max 128 bytes)             |
| PWM MEASUREMENT                        | Integer: 0-100                  | Duty cycle: 0-100                    |
| TRAFFIC LIGHTS                         | ALL_ON                          | 18-bit binary number (all led states |
|                                        | ALL_OFF                         |                                      |
|                                        | ALL_RED                         |                                      |
|                                        | HORIZONTAL_YELLOW               |                                      |
|                                        | HORIZONTAL_GREEN                |                                      |
|                                        | VERTICAL_YELLOW                 |                                      |
|                                        | VERTICAL_GREEN                  |                                      |
| BINARY STATES                          | TL(1-4) (RED/GREEN/YELLOW       | Integer: 0/1                         |
|                                        | PL(1-2) (RED/GREEN/BLUE)        |                                      |
|                                        | TL(1-4) (RED/GREEN/YELLOW       |                                      |


**Examples:**
```Robot
check if    UART is Hello World!
check if    PWM_MEASUREMENT is 45
check if    TRAFFIC_LIGHTS are ALL_ON
check if    TL3_RED is 1
check if    PL1_BLUE is 0
```


# Further Reading

For further understanding of Robot framework beyond the specific functionalities mentioned on this page, a set of links below can be a useful start: 

* [User Guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)



