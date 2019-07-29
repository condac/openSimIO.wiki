If you have an Arduino or arduino compatible board that is not tested yet you will need to create config for number of pins in boards.h 

If you have tested or created config for a board please write an issue and share the details so we can include it. 

## Boards tested

### Uno
Works great. 
### Mega 2560
Works great. 
### Nano
Works great.
### Due
Works with some issues:
* needs openSimIO version: v0.1.2 or newer
* **Freezes after ~30s when using ethernet shield**
* Missing watchdog function
* Have some freezing issue if serial chain is enabled and not connected. 

### Leonardo
Not recommended. 

## Extra hardware tested

### Ethernet shield 1 W5100
Works great. 
Tested with following boards:
* Uno
* Mega
* Due
### Ethernet shield 2 W5500
Works great. 
Tested with following boards:
* Uno
* Mega