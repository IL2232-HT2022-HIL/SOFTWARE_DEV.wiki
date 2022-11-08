# 📖 Overview

In order to make the communication scalable in the future, the communication strategy is kept simple. It is expected that additional complexity can be implemented in the server client if needed. 

## 🛰️ Message structure between client and server

This project heavily relies that code is written in both Python and C. It is therefore sought after to establish a communication strategy that is both easy to handle in respective programming languages. Since C does not natively support data structures such as dictionaries or strings, 
the communication will be in a form that is by default supported by both C and Python. It should also be easy to encode messages into something that can be transmitted over ETHERNET or UART, and at the same time also be analyse-able with measurement tools, such as oscilloscopes. Because of this, integer arrays became the chosen structure for the communication. 

In order to make the communication easily readable for humans, without having to send strings over the communication link, a set of defines found in the _HiL_config.h_ file is established to encode numbers into actual keywords. The idea is that it is desired to handle the parsing of the message in C as if we dealt with strings, but we represent every keyword by an integer instead without losing any readability. From a user perspective, the parsing will look no different compared to using dictionaries since the defined values are replaced in compile time. The only important part is that all messages agree with the defined communication strategy found on this page and that the client side and server side have the same integer selected for every keyword. This can easily be established if a script is developed that auto-generates the __HiL_config.h__ file based on the `HiL_client_config` file. This feature does not exists today, so the developer will have to make sure the config files matches manually.  

The size of a transmitted integer array is as of today 2-4 integers long. What is common for every Client transmission is that the message is composed of three main parts: <br>
**The request:** <br>
Specifies what kind of action should be taken. It could either be that a certain switch should be actuated or that certain information is wanted from the board. 

**The object:** <br>
Specifies the actual peripheral or other object that the requested interaction comes from. This could be a specific switch, or a specific emulated sensor that should change its output value. 

**The action:** <br>
This keyword specifies the actual action that is requested. It could be the specified state of the selected switch or contain the specified value that an emulated sensor should output. 


 

The message found in the array has three main parts: the _REQUEST_, the _OBJECT_ and the _ACTION_ part. The REQUEST tells the HiL-board what kind of action should be taken, the _OBJECT_ part tells the board what specific object should be affected and the _ACTION_ specifies the exact action that should be taken.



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
