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
Only accept ONE argument listed in BINARY_OBJECT.

**EXAMPLES** <br>
`turn on | button3_A`

## `turn off`

**DESCRIPTION** <br>
Instruction to turn off a BINARY_OBJECT. Once OFF, keeps OFF.<br>
Only accept ONE argument listed in BINARY_OBJECT.

**EXAMPLES** <br>
`turn off | button3_A`