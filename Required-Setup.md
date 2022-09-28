# [Robot Framework](https://robotframework.org/)

**Features:**
* Python-based automation framework for acceptance testing
* Generic, application and technology independent
* Highly modular
* Core framework is oblivious of the system under test
* Test libraries connect system under test and core framework


**Installation for windows:**
* Step 1. Have Python installed (On Windows, make sure to add Python to PATH)
* Step 2. Install Robot Framework with pip: `pip install robotframework`
* Step 3. Check the installation was successful:  `robot --version`
* You can also see a full guide at [Installation instructions](https://github.com/robotframework/robotframework/blob/master/INSTALL.rst)

**Installation of [RIDE](https://github.com/robotframework/RIDE) for windows:**
* Install RIDE: `pip install --pre robotframework-ride`
* Open RIDE in Python `Scripts` folder: `python ride.py`

**Installation for Mac:**
* Step 1. Install Python3 and PIP (Check that the path for python and pip is added to the .bash_profile, if not add it manually)
* Step 2. Install Robot Framework: `pip3 install robotframework`
* Step 3. Install Pypubsub: `pip3 install Pypubsub`
* Step 4. Install wxPython: `pip3 install wxPython`
* Step 5. Install Pygments: `pip3 install Pygments`
* Step 2. Install psutil: `pip3 install psutil`

**Installation of [RIDE](https://pypi.org/project/robotframework-ride/#files) for mac:** 
* Step 1. Download and unzip the file, go to the unzip directory, and execute installation command: `python3 setup.py install`
* Step 2. Update RIDE to beta version:  `pip install -U --pre robotframework-ride`
* Step 3. open RIDE `cd PATH`(the path for python in .bash_profile)
`pythonw ride.py`

***
**A Simple Example of using Python Scripts on Robort Framework:**
* Tools: 
Python 3.8, Robort Framework, RIDE
* Steps & Codes:
* Step 1: Build a new library in Python `Lib/site-packages` folder:  
New folder name:  
`HiLLibrary`  
Files:  
1. `HiLclass.py`  
Codes:\
![1664357856441](https://user-images.githubusercontent.com/113603252/192745477-b1c0d5da-5613-4282-be6d-46d4ed2f3411.png)
2. `__int__.py`\
Codes:\
![63b1c72b65b04925f20932c3f4626cf](https://user-images.githubusercontent.com/113603252/192745822-1454f583-90a7-4b02-996d-ed06f80496fb.png)
* Step 2: Build Project, Test Suite, Test Case in `RIDE`:
1. Build Project: `File -> New Project`, choose `Directory` to make it a folder
2. Build Test Suite: `Right-click the project -> New Suite`
3. Build Project: `Right-click the test suite -> Test Case`
* Step 3: Setup the Library:
1. Double-click the test suite, and click `Library` on the right.
2. `Browse` the `HiLclass.py` file.
* Step 4: Write test case:
1. Double-click the test case
2. Use the keyword like this:  
![75dd5be0f4010f67ac189d078b27ac6](https://user-images.githubusercontent.com/113603252/192750209-eefe87ea-9497-4ce9-842d-88f5d8d921e4.png)  
OR:  
Write the test case on `Text Edit` page:  
![7cf2432ba1b5063efc003077180af85](https://user-images.githubusercontent.com/113603252/192750807-44c08a2a-9d86-43f1-9426-0acc0d7b262c.png)
* Step 5: Run the test case:
1. Choose your test case  
![e31bd8777657bd42ccf46e52fb3b581](https://user-images.githubusercontent.com/113603252/192751695-32379582-219e-4ed6-82c5-102912efa5e9.png)
2. Click the green bug to run with debug  
![ccb5a27e9132d84fdab286f2e7dbb3c](https://user-images.githubusercontent.com/113603252/192751581-f796f97d-057a-41a2-98a1-1c195d1ad7a9.png)
* Step 6: Results:  
![26e678550b12ccbf0ab7f5f9b660b25](https://user-images.githubusercontent.com/113603252/192751992-4b3e29a4-c283-4913-b1b7-63bb6d32df5c.png)



***

**_**Note: Further reading will be done for the following parts to find out which ones are useful for our KTHHIL project:_**


**Get Familiar with Robot Framework:**
* [User Guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)\
Reference manual explaining all Robot Framework features in detail.
* [Quick Start Guide](https://github.com/robotframework/QuickStartGuide/blob/master/QuickStart.rst)\
Introduces the most important features of Robot Framework and acts as an executable demo.
* [How to write good test cases](https://github.com/robotframework/HowToWriteGoodTestCases/blob/master/HowToWriteGoodTestCases.rst)\
Guidelines for writing good test cases using Robot Framework.
* [Dos And Don'ts](https://www.slideshare.net/pekkaklarck/robot-framework-dos-and-donts)\
Slide set loosely based on 'How to write good test cases' guidelines.
* [Public API](https://robot-framework.readthedocs.org/en/latest/)\
Public API for writing your own tools against Robot Framework.
* [Introduction Slides](https://www.slideshare.net/pekkaklarck/robot-framework-introduction)\
Generic Robot Framework introduction slides.
* [RPA tutorials](https://robocorp.com/docs/courses)\
Robocorp RPA tutorials, courses, and guidelines
* [Robot Framework katas](https://github.com/eficode-academy/rf-katas)\
Series of exercises and examples how to get started with test automation. No prior knowledge of test automation required.

**Demos:**
* [Web Demo](https://github.com/robotframework/WebDemo)\
Demonstrates how to create tests and higher level keywords. The system under test is a simple web page that is tested using SeleniumLibrary.
* [Robot Demo](https://github.com/robotframework/RobotDemo)\
Demonstrates how to create tests and test libraries. The system under test is a simple calculator that is tested using a custom library.
* [Demo: ATDD with Robot Framework](https://code.google.com/p/atdd-with-robot-framework/)\
How to use Robot Framework for Acceptance Test Driven Development (ATDD) a.k.a. Specification by Example.
* [Demo: Using C with Robot Framework](https://bitbucket.org/robotframework/cdemo)\
This simple example demonstrates how to use C language from Robot Framework test libraries.
* [Demo: Robot Framework RPA example projects](https://robocorp.com/portal/)\
A library of sample RPA projects and code snippets built on Robot Framework
* [Demo: Remote interface](https://github.com/jg8481/robotframework-scala-remote-library)\
Example demonstrates how to use Robot Framework's [Remote interface](https://github.com/robotframework/RemoteInterface) to call test libraries written in any programming language.


**_Acknowledgement: This page is based on and transfered from [Robot Framework Website](https://robotframework.org/)_**
