In order to get a modular way of working with code in CUBE IDE, it has been decided that certain code organisation should take place.
As of now, there exists several source files: 

* _controller
* _gateway
* user_commands
* HiL_config 


The reasoning behind this split is to modularise the code as much as possible. We can, for example, either use usb or ethernet in the future, and the only change that would be required is what code is executed from the controller code. 