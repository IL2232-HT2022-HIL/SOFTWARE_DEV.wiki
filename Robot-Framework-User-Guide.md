# File Structure

> *** Settings *** <br>
Library RobotFrameworkLib.py <br>
*** Test Cases *** <br>
Test "put test name here" <br>
"put keywords here" [one '|' or at least four spaces] "put arguments here"

# 🔑 Keywords


## `turn on`

**DESCRIPTION** <br>
Instruction to turn on a BINARY_OBJECT. Once ON, keeps ON.<br>
Only accept ONE argument: [BINARY_OBJECT].

**EXAMPLES** <br>
`turn on | button3_A`

## `turn off`

**DESCRIPTION** <br>
Instruction to turn off a BINARY_OBJECT. Once OFF, keeps OFF.<br>
Only accept ONE argument: [BINARY_OBJECT].

**EXAMPLES** <br>
`turn off | button3_A`

## `push`

**DESCRIPTION** <br>
Instruction to turn on a BINARY_OBJECT for a certain time, then turn it off.<br>
Only accept FOUR arguments: [BINARY_OBJECT], "for", [An integer], [TIME_UNITS].

**EXAMPLES** <br>
`push | button3_B for 3 seconds`


## `tune`

**DESCRIPTION** <br>
Instruction to tune the potentiometer to a certain voltage value.<br>
Default unit: V.<br>
Only accept THREE arguments: "POT", "to", [An integer].

**EXAMPLES** <br>
`tune | POT to 1.5`


## `set_temp`

**DESCRIPTION** <br>
Instruction to set the temperature on the temperature sensor to a certain Celsius degree.<br>
Default unit: Celsius degree.<br>
Only accept THREE arguments: "TEMP_SENSOR", "to", [An integer].

**EXAMPLES** <br>
`set_temp | TEMP_SENSOR to 35`


## `set_humi`

**DESCRIPTION** <br>
Instruction to set the humidity on the humidity sensor to a certain percentage.<br>
Default unit: percentage (%).<br>
Only accept THREE arguments: "HUMI_SENSOR", "to", [An integer].

**EXAMPLES** <br>
`set_humi | HUMI_SENSOR to 44.5`