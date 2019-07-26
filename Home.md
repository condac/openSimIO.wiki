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


