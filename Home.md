## Goal

The goal of this project is to demonstrate weather client program which retrieves weather information using a weather.gov api in json format and displays weather information.

## Setup and installation:

1. To execute this project, python3 interpreter, Pycharm IDE (PyCharm 2017.2.2 (Build #PY-172.3757.67)) are required.

## Download the necessary files from the below links: 

* [Python v3.6.2](https://www.python.org/downloads/)

* [Pycharm community IDE](https://www.jetbrains.com/pycharm/download/#section=windows)

Install python3 and Pycharm IDE. After installation, open select interpreter as python3 in Run/Debug configuration as shown below.

![alt text](https://github.com/sudheerExperiments/A-Weather-Client-Using-JSON/blob/master/Images/PyCharm1.jpg)

## Requirements check:

The program uses **requests** and **urllib3** library to connect to server. Check for the libraries before running the program: `conda list`

Check for the below packages:

1. Requests

![alt text](https://github.com/sudheerExperiments/A-Weather-Client-Using-JSON/blob/master/Images/PyCharm2.png)

**Note: The project should be executed only in Python3 and doesn’t work in python2.7. I recommend checking python version before testing the project.**

The *python version* can be checked by running the command: `python --version`

## Project execution:

### Using PyCharm IDE:

1. Run *GUI_design.py*. Right-click on the file or in the code window and select *Run*.

The program will display an interface which is used to send requests to get weather information.
 
The program can also be executed simply by clicking *Ctrl + Shift + F10*.

![alt text](https://github.com/sudheerExperiments/A-Weather-Client-Using-JSON/blob/master/Images/PyCharm3.png)

2. The below window will open once the program is executed.

![alt text](https://github.com/sudheerExperiments/A-Weather-Client-Using-JSON/blob/master/Images/PyCharm3.png)

### Submit feature:

Enter latitude and longitude in the text boxes and click on *submit* to get weather information.

![alt text](https://github.com/sudheerExperiments/A-Weather-Client-Using-JSON/blob/master/Images/PyCharm4.png)

A message **submit message called** will be displayed. This message indicates that request is sent to the server. Once the information is received it will be populated into fields as shown below.

![alt text](https://github.com/sudheerExperiments/A-Weather-Client-Using-JSON/blob/master/Images/PyCharm5.png)

### Clear feature:

Click on **clear** to clear entries. This will clear latitude and longitude information and weather information.

![alt text](https://github.com/sudheerExperiments/A-Weather-Client-Using-JSON/blob/master/Images/PyCharm6.png)

### Refresh feature:

Click on **refresh** to refresh latest weather data. This will use the previous entered values to get updated weather information.

![alt text](https://github.com/sudheerExperiments/A-Weather-Client-Using-JSON/blob/master/Images/PyCharm7.png)

>Note: The weather information will be updated for every hour. Refresh feature will display new information after an hour only.

## Limitations:

* Temperature trend is displayed as **null**, because a null value is received in the json message.

References:

* [Tkinter tutorial](https://www.tutorialspoint.com/python/tk_entry.htm)
* [Parsing image through http request](https://stackoverflow.com/questions/27599311/tkinter-photoimage-doesnt-not-support-png-image)
* [Tkinter clear option usage](http://effbot.org/tkinterbook/entry.htm)
* [Python requests library](https://pypi.python.org/pypi/requests/2.11.1)