All MATLAB scripts are revived to be transparent and more efficient. Controllers and actuators are made as external functions in the separates M-files. Variables used in files are in a section named [List of variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables). 

***

### Contents
* [About Smart Team](https://github.com/oravec-juraj/vesna/wiki/Smart-Team-Winter-2022)
* [1 On/Off control](https://github.com/oravec-juraj/vesna/wiki/1-On-off-control)
* [2 Review control code](https://github.com/oravec-juraj/vesna/wiki/2-Review-control-code)
* [2.1 Errors](https://github.com/oravec-juraj/vesna/wiki/2.1-Errors)
* [2.2 Arduino API Cloud](https://github.com/oravec-juraj/vesna/wiki/2.2-Arduino-API-Cloud)
* [2.3 External files](https://github.com/oravec-juraj/vesna/wiki/2.3-External-files)
* [3 SmartSensor based on the neural network](https://github.com/oravec-juraj/vesna/wiki/3-SmartSensor-based-on-the-neural-network)
* [4 Documentation](https://github.com/oravec-juraj/vesna/wiki/4-Documentation)
* [List of variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables)

***
# VESNA_CONTROL

> !!! When interrupting the control script, it is necessary to call
>      the function terminator.m. Turns off actuators in Vesna. This
>      prevention of damage to the greenhouse must be done manually. !!!

Vesna intelligent greenhouse control script. M-file provides comprehensive management of several measured variables of the system, including diagnostics of problems, detection of emerging anomalies, or providing support to the user.

Variables control in the code is decentralized. Each controlled [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#vesna_control) (temperature, humidity, lighting, soil humidity), including door position detection based on neural network model and greenhouse ventilation, is based on external functions, creating individual control sections of Vesna. They download (measured) data from the Arduino API Cloud, where the values of control output are subsequently sent. In the event of a malfunction, the user is informed by e-mail, while program tries to solve the emerged problem. A summary e-mail at the end of the day will provide the user with an overview of control settings during the day. Another option is to change the control from automatic to manual, when the user controls the measured quantities himself.
### List of used functions
*   anomalies         - detects unexpected control behaviour (anomalies)
                       and sends a signal to eliminate them
*   doorM             - detects door position on Vesna. If they are open,
                       sends a command to turn off the contol (set
                       stand-by mode)
*   fanM              - temperature & ventilation control (on/off
                       controller)
*   heatM             - temperature control (PID controller)
*   humidM            - humidity control (on/off controller)
*   irrigM            - irrigation control (on/off controller)
*   lightM            - lighting control (on/off controller)
*   load_data         - loads data from Arduino API Cloud
*   send_data         - sends data to Arduino API Cloud
*   smmr              - sends summarization data e-mail to user
*   Vesna_init        - initialization basic variables

***
# VESNA_INIT
File for initialization of basic variables in Vesna greenhouse control. Initialization file of Vesna includes [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#VESNA_INIT). M-file doesn't require any input parameters. Output parameters provide basic initialization (setup) of variables which entry control file even before control loop.


# Door

Vesna greenhouse door position detection file includes [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#door). DoorM file consists of a function that provides the command 'skip' to turn off the control in the greenhouse as an output parameter. It requires an input parameter 'door_val' which numerically indicates the position of the door. If the door is ajar, in such case the control is switched to stand-by mode - temperature, humidity and ventilation control are switched off, light stays on.

### List of used functions
*    send_data     - send data to Arduino API Cloud - control inputs, door
                   position.

*    email2        - send notification e-mail about detected opened door. It
                   requires email 'door' id parameter.



# Fan
The cooling and ventilation control file can be found in script named fanM.m with [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#fan). In M-file is an external function that provides the value of the control input and the current value of the sampling period as output parameters. It requires a series of input parameters that are used to set a control input for fan. The system controller is two-position (on/off), based on maximum preferred temperature, respectively ventilation cycle.


***
# Heat
File for heating of the Vesna greenhouse. M-file consists of [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#heat) 
and a function that provides the value of the control input and error in current and previous sampling pariod (and control error in k-2 period) and the mean value of the measured temperature. It requires a series of input parameters that are used to set a control input of temperature regulation. System uses the PID type of controller.

### List of used functions
*   PID_con       - incremental proportional-integral-derivative type of controller

***
# PID_con
File for setting the control input of the PID controller. M-file consists of a function that provides the series of control output parameters. It requires a series of input parameters to set control input.


***
# Humidity
File fanM is for humidifying of the Vesna greenhouse. M-file consists of [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#humidity) a function that provides the mean value of the humidity and the control input as output parameters. It requires a series of input parameters that are used to set a control input of humidity regulation. The system controller is two-position (on/off), based on the minimum and maximum preferred humidity.

***
# Irrigation
File for irrigating of the Vesna greenhouse. M-file consists of [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#irrigation) and a function that provides the irrigator control input as output parameter. It requires the soil humidity and minimum preferred soil humidity as input parameters. The system controller is two-position (on/off), based on the minimum preferred soil humidity.

***
# Light
M-file consists of [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#light) and a function that provides the lighting control input as output parameter. It requires a series of input parameters that are used to set a control input of the lighting control. The system controller is two-position (on/off), based on the external light intensity as well as daytime/night-time lighting mode.

***
# Terminator
File for turning off control of Vesna. M-file does not require any input or output parameters. It terminates the control cycle and turns off all actuators in the greenhouse. This MUST be called after inturrapting 'vesna_control' to prevent the undesirable behaviour and damage of the system device.

###  List of used functions
*   reconnect     - connection to the Arduino API Cloud which ensures data
                   transfer between the server and the control script.
*   write_data    - write data to the Arduino API Cloud. All values are set
                   to zero. 

***
# Plant_set
File for assigning plant data from local dataset. M-file consists of [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#plant_set) and a function that provides the series of plant assigned data as output parameters. It requires specific plant ID and datetime control time as input parameters.

###  List of used functions
*   data          - loaded JSON plant data

***
# default.json
File with default values of Eco greenhouse VESNA are loaded after crash.

***
# SMMR
File for summarization of Vesna data for the last day. M-file consists of [variables](https://github.com/oravec-juraj/vesna/wiki/List-of-variables#smmr) and a function that provides the ID value, which indicates whethe summarization data was/wasn't already sent. It requires a series of input data for current Vesna status. Once the night-time control time occurs, a summarization mail is sent to the user.

### List of used functions
*   credentials2  - loads e-mail credentials
*   errors        - checks the type of error that occurred