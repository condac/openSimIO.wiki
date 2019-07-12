Welcome to the openSimIO wiki!

## Installation
* Download and unzip the latest release zip file with the x-plane plugin in your xplane plugins folder (X-Plane 11/Resources/plugins)
* Create a config file (X-Plane 11/Resources/plugins/openSimIO/config.txt) (TODO create example config)
* Download and install Arduino program if you do not have it. ( It is needed to compile and upload firmware to your arduino)
* Download the latest source code in the master branch. There you find the iotest arduino project. 
* Select the right arduino board and upload the program to your arduino. 


## Unusable pins
Important to notice that if you are using an ethernet shield there are some pins that you can no longer use on your arduino. 
pins that you can not use: 
* Uno 4, 10, 11, 12, 13 (and if you use serial chain 0, 1)
* Mega 4, 10, 50, 51, 52, 53 (and if you use serial chain 0, 1, 18, 19)


## How to interface with openSimIO
The arduino part of openSimIO is meant to be compatible with any game or program, but you will have to write the plugin on the computer side yourself. There is a plugin for x-plane because it was the main function I needed. If you write a plugin yourself, please consider sharing it back so other might have use for it also. 

### Setting configs
Your plugin is expected to send a config to each arduino saying what pin should do what. When the arduino have recieved the config string it saves it in flash memmory so it remember it on power loss.
The strong should look something like this:
```
{1;2;0;D3,1,0;A2,5,3;}
```

* ```{1;2;0;``` Header part: masterId followed by slaveId seperated by semicolon ; Third value is if we want to save this config to onboard flash in the arduino.
* ```D3,1,0;``` Pin config: Pinname,pinMode,extraInfo; Pin name should be "arduino format" D3 or A12. pinMode is the number you find in iotypes.h for different behavior, extraInfo is an extra integer of information that can be used, with AI_FILTERED for example it is the deadband. Pin configs info is seperated with comma while each pin is seperated with a semicolon ;
* ```;}``` end part: Make sure you have a semicolon ; at the end and close with semibracket }

### Reciving data
Data should be sent unmanipulated and as its raw value to save cpu time. Only exception is some filtering to reduce unnecessary serial communications on for example analog inputs that are not realtime sensitive. 
```
{99;1;2;D3 1;A2 867;} 
```
This string tells the plugin on address 99 that slave 2 on master 1 have the value 1 on D3 and 867 on A2


### Sending data
Sending data sould be in pre scaled formats. for example if you want to control a pwm output you should send the value 0-255 that have already been scaled and trimmed in your plugin software. we do not waste code and time for unecesary convertions in the arduino.
```
{1;2;D3=0;D7=221;} 
```
This string tells slave 2 on master 1 to set D3 to 0 and D7 to 221. (if D7 is set to PWM output)

### Addressing multiplexed data
Note: for future develeopment.
If you need to address a subvalue that is multiplexed. one digital pin sould be named to identify the multiplexer and the pin inside the multiplexer should be added with a dot and number. For example if digital pin 5 have a multiplexer with 16 pins adressing should look someing like this D5.12