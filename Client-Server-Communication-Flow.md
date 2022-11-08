# Overview


In order to make the communication scalable in the future, the communication strategy is kept simple. It is expected that additional complexity can be implemented in the server client.

## Input message structure from Python Client

The input to the HiL-board from the python client is an array of integers. The size of the integers is by default 3 integers long, and can be extended for certain python client commands. The message found in the array has three main parts: the _REQUEST_, the _OBJECT_ and the _ACTION_ part. The REQUEST tells the HiL-board what kind of action should be taken, the _OBJECT_ part tells the board what specific object should be affected and the _ACTION_ specifies the exact action that should be taken.

What the values of the _REQUEST_, _OBJECT_ and _ACTION_ is in turn encoded in the HiL_config.h file. 

Since C does not natively support data structures such as dictionaries or strings, _REQUEST_, _OBJECT_ and _ACTION_ are encoded as defines with a corresponding integer. These defines can be found in the _HiL_config.h_ file. The idea is that it is desired to handle the parsing as if we dealt with strings, but we represent every keyword by an integer instead. 

The general **input** structure is the following: <br />
`input_array = [REQUEST, OBJECT, ACTION]`

Example: if a user would want to turn on a led, the message could be:<br />
`actuate_SW5_ON`

with the encoding, it could be translated into: <br />
`[0,5,1]`







# Supported communication as of today: 

Messages sent from the HiL-board server: <br>
[ VALUE1, VALUE2 ]

For sending data: <br>
[ REQUEST, OBJECT, ACTION1, ACTION2 ]

For requesting data: <br>
[REQUEST, OBJECT_GROUP, OBJECT ]
