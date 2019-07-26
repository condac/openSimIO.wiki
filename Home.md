Welcome to the openSimIO wiki!

## Installation
You need to know how to upload code and use your arduino before continuing. A good place to start is on the official home page https://www.arduino.cc/en/Guide/ArduinoUno#toc2

* Download and unzip the latest release zip file with the x-plane plugin in your xplane plugins folder (X-Plane 11/Resources/plugins)
* Create a config file (X-Plane 11/Resources/plugins/openSimIO/config.txt) (TODO create example config)
* Download the latest source code for the release. There you find the "iotest" arduino project. 
* Select the right arduino board and upload the program to your arduino. 
* Read the configure section to setup a config for your system. 

## Configure
First you need to configure the Arduino project if you are using Ethernet or USB to connect your Arduino.
* Open the Arduino project in the Arduino IDE. 
* Select the ```Config.h``` tab
* Scroll down until you see ```//#define ETHERNET```
* Uncomment this line by removing the ```//``` to use Ethernet. And change MAC and Ip address to work with you network setup.  


If you want to use USB leave it commented.  


Using extra functions like steppers you need to do the same thing and uncomment the define statement in the Config.h file. Functions that make a big impact on memory usage or how the program works are not enabled by default. 

* Once you have made all changes compile and upload it to your arduino.  


Next we need to create a config file in the x-plane plugin folder. There is a example config for USB and Ethernet you can copy and use to test if everything works. 
* Copy and rename ```exampleconfigusb.txt``` to ```config.txt```
* Open config.txt and change the name of the serial port to match what your Arduino is using.


## Unusable pins
Important to notice that if you are using an ethernet shield there are some pins that you can no longer use on your arduino. 
pins that you can not use: 
* Uno 4, 10, 11, 12, 13 (and if you use serial chain 0, 1)
* Mega 4, 10, 50, 51, 52, 53 (and if you use serial chain 0, 1, 18, 19)


