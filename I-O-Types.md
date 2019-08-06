
## DI_INPUT_PULLUP 
Digital input. Will set the pullup resistors built in into the arduino.  
Config parameters used: 
* Reverse
* xplaneDataRef
* xplaneMin
* xplaneMax

### Arduino side
The signal is reversed inside the arduino because the most common way to use this function is with a button that pull the pin low when activated. 
### Plugin side
Can reverse signal if reverse is set.  
Will transform the signal to xplaneMin and xplaneMax when input is 0 or 1


## DI_INPUT_FLOATING 
Digital input. Floating input without any pullup.  
Config parameters used: 
* Reverse
* xplaneDataRef
* xplaneMin
* xplaneMax

### Arduino side
The signal is reversed inside the arduino because the most common way to use this function is with a button that pull the pin low when activated. 
### Plugin side
Can reverse signal if reverse is set. 
Will transform the signal to xplaneMin and xplaneMax when input is 0 or 1

## DI_INPUT_STEP 3 // Will step increase a value while holding the button presed

## DO_BOOL
Used for digital out HIGH LOW for example lights.  
Config parameters used: 
* Reverse
* pinMin
* pinMax
* xplaneDataRef
* xplaneMin
* xplaneMax

This will set the output if the dataref value is greater than (but not equal to) xplaneMin and turn it of again if the value is greater than (but not equal to) xplaneMax. So it will be on in the range between min and max. 

You need to set pinMin to 0 and pinMax to 1 for normal operation. If you need to reverse set reverse to 1, (do not set min to 1).


## AI_RAW 4 
Analog input. Not filtered. 
Use only with main flight control, this will most likely update every frame.  
Config parameters used: 
* Reverse
* center
* pinMin
* pinMax
* xplaneDataRef
* xplaneMin
* xplaneMax
* extraInfo

### Arduino side
Reads the analog value and send it directly as it is. 
On most common arduino boards this is a 10-bit value 0-1023. On Arduino Due this is a 12-bit value for more precision. 

### Plugin side
Reverse and transform the value from pinMin, pinMax and center to xplaneMin and xplaneMax. 
ExtraInfo = 0 is linear behavior, extraInfo = 1..n exponential curve. 1 is slight curve, higher number is more curve. 

## AI_FILTER 5 // 
Analog input. Noise and deadband filtered to avoid lot of communication spam. 
Preferred to use this on secondary things that can handle the loss in small precision .  
Config parameters used: 
* pinExtra // TODO
* Reverse
* center
* pinMin
* pinMax
* xplaneDataRef
* xplaneMin
* xplaneMax
* xplaneExtra // TODO

### Arduino side
Reads the analog value and only update it if it moves more than the deadband set with pinExtra. 
On most common arduino boards this is a 10-bit value 0-1023. On Arduino Due this is a 12-bit value for more precision. 

### Plugin side
Reverse and transform the value from pinMin, pinMax and center to xplaneMin and xplaneMax. 
xplaneExtra = 0 is linear behavior, xplaneExtra = 1..n exponential curve. 1 is slight curve, higher number is more curve. 
## AI_OVERSAMPLE 6 
Analog input. Read the value multiple times to fake higher resolution, for main flight controls that have limited use of the analog range.
WARNING, this is not guarantied to make things better, it depends on noise and conditions and the results will vary!
Use only with main flight control, this will most likely update every frame.  
Config parameters used: 
* pinExtra // TODO
* Reverse
* center
* pinMin
* pinMax
* xplaneDataRef
* xplaneMin
* xplaneMax
* xplaneExtra // TODO

### Arduino side
Reads the analog value 10 times and return the sum of all 10 readings .
Returns value 0-10230. 

### Plugin side
Will always divide the input from arduino with 10 to compensate for the oversampling, it will do this in a int to float conversion so no values are lost. pinMin,pinMax still ranges 0.0-1023.0 to make it easy to switch modes without changing the calibration. 
Reverse and transform the value from pinMin, pinMax and center to xplaneMin and xplaneMax. 
xplaneExtra = 0 is linear behavior, xplaneExtra = 1..n exponential curve. 1 is slight curve, higher number is more curve. 
## AO_PWM 130 // TODO // Only on PWM pins
## AO_DAC 131 // TODO // Only on DUE boards
## AO_SERVO 132 // TODO
## DI_ROTARY_ENCODER_TYPE1 10
## DO_HIGH 133 // Use with care, do not load more than 20mA on pin!
## DO_LOW 134 // Use with care, do not load more than 20mA on pin!
## USED 13 // Used by functions that need extra pins, not sure if we need this or just use 0
## DI_3WAY 14 // TODO 3-way switch
## DI_3WAY_2 15 // 3 way switch with special function, uses 4 wires
## DO_TM1637_DEC 135 // Display decimal number

## DI_4X4
4x4 key matrix.

Config parameters used: 
* pinExtra
* reverse
* center (push and hold mode)
* xplaneDataRef
* xplaneMin
* xplaneMax
* xplaneExtra


### Arduino side
Arduino only send a integer 0-16 based on what button i pressed. Since this kind of key matrix can not handle 2 buttons at the same time this is enough. It is up to the plugin to handle the rest. 

### Plugin side
xplaneExtra is used to tell the simulator how the button will work.
* 0: Push and release. When the button is pressed it will set 1, when released it will set back to 0.
* 1: Toggle. When the button is pressed it will read the current value from xplane and invert it. No action on release.
* 2: Push and hold. Will increase the value with the value specified in center while holding the button pressed.  