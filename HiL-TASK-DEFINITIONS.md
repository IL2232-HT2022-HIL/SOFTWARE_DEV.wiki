
# 🔖 HIL TASK DEFINITIONS


In this page, we explain the fundamental functionality of the RTOS tasks that we need to include in this project. They all follow the same structure and should be modular enough to plug in and out as common programming functions. 

## 💀 SKELETON:

**DESCRIPTION: **
* What the functionality is 
* what hardware does this function use? 

INPUT:
What do we believe the inputs of this function should be? 

RETURN VALUE: 
How does the output look like (return value, semaphore use, etc.) 


## FUNCTIONS 

### Binary Push function
DESCRIPTION: 
Any button or switch can use this function to change its state. 
In the IOC file, the buttons and switches are assigned to GPIO output pins in different modes (PUSH PULL or OPEN DRAIN).

INPUT: 
What button or switch we want to change, only name provided with desired state. 

RETURN VALUE: 
None, this is a directional function. 


### Binary read function
DESCRIPTION: 


INPUT: 

RETURN VALUE: 




