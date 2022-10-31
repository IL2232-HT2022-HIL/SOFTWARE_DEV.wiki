# Function Overview


# Detailed Function Description

## `HiL_mcu_commands_potentiometer_emulator` (Potentiometer Emulation)

**DESCRIPTION** <br>
The MCU shield has a potentiometer that should be used to adjust the brightness of the leds controller by the 74HC595D shift register. The potentiometer can output any value between _0 V_ - _3.3 V_. The potentiometer is connected to a 12-bit ADC. This task emulates the behaviour of the real potentiometer by using a 12-bit DAC on the HiL MCU board. The HiL board will be requested by the server client to produce a certain voltage at the given DAC output, and do so continuously. 

