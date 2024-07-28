
![NodeMCU ESP32-WROOM-32D Development Board](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/23c9b4ed-1ca1-451c-8ff9-bca799c99e4c) ![MCP23017 16-bit I:O Expander](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/1e15201d-e344-418b-b6d3-e0dd4d5239c6) ![Youmile LAN8720 Ethernet module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/e5d7b98d-196d-4f9d-882f-809782319df9) ![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/b5449abd-ee29-44b8-97f4-47b7f4882463)

* NodeMCU ESP32-WROOM-32D development board 
* MCP23017 16-bit I/O Expander (Multiplexer) -- used for all digital input and outputs because the WT32-ETH01 only provides three usable GPIO pins. 
* Youmile LAN8720 Ethernet module
* 5V 2 Relay Module for the outputs 
* Battery backup charging, switchover and sensing as described in 'Power supply options' below 

In other words, a combination of the processor from solution 1 (not ESP32-S2), the I/O expander from Solution 2 (to overcome the pin limitations) and the Ethernet module from Solution 4 (more likely to work with ESP32D?). It would lose space compared with Solution 2 by having a separate processor boards, but make it up again by not needing the FTDI card (the NodeMCU ESP32-WROOM-32D has serial programming via USB).  

Sadly, this one failed due to what looks like another ESPHome issue "ETH Driver instal error". I will report it on GitHub, but until there is a resolution, this solution will not work. 
