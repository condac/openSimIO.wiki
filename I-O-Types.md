
## DI_INPUT_PULLUP 
Digital input. Will set the pullup resistors built in into the arduino. 
Config parameters used: 
* Reverse
* xplaneDataRef
* xplaneMin
* xplaneMax

### Arduino side
The signal is reversed inside the arduino because the most common way to use this function is with a button that pull the pin low when activated. Arduino will send
### Plugin side
Can reverse signal if reverse is set. 
Will transform the signal to xplaneMin and xplaneMax when input is 0 or 1


## DI_INPUT_FLOATING 2
## DI_INPUT_STEP 3 // Will step increase a value while holding the button presed
## DO_BOOL 129 // digital out 1 or 0
## AI_RAW 4 // Use only with main flight control, this will most likely update every frame
## AI_FILTER 5 // Use this, Noize and deadband filtered to avoid lot of communication spam. 
## AI_OVERSAMPLE 6 // TODO // Read the value multiple times to fake higher resolution, for main flight controls that have limited use of potensoimeter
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
