
![NodeMCU ESP32-WROOM-32D Development Board](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/23c9b4ed-1ca1-451c-8ff9-bca799c99e4c) ![MCP23017 16-bit I:O Expander](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/1e15201d-e344-418b-b6d3-e0dd4d5239c6) ![USR-E1 W5500 Ethernet Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/55524bc0-6da5-4ce0-be32-e2775bd54203) ![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/b5449abd-ee29-44b8-97f4-47b7f4882463)

This is as Solution 5 except for the use of the USR-E1 W5500 Ethernet module. This one did work! 

The NodeMCU ESP32-WROOM-32D has a few more available I/O pins than the DevkitC but the W5500 SPI interface uses six, so there are still not enough left for all inputs and outputs unless the I/O expander is used. It is however possible to put the output relays directly on the board, so there are several spare inputs available and a few more outputs, should more be required. 

As the USR-E1 W5500 Ethernet module is smaller than the Youmile LAN8720, the board is slightly less crowded. 
The NodeMCU ESP32-WROOM-32D and USR-E1 have single headers, making wiring easy. 

