![WT32-ETH01 Ethernet Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/cc59d0e6-dcc3-46b8-9c7f-a51528e609b2) ![MCP23017 16-bit I:O Expander](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/aea0ee45-b26d-41b7-8dc9-5310433a2503) ![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/0435f69b-04e2-47e8-b99a-1fbf023083ea) ![FT232RL 3 3V 5 5V FTDI Mini USB to TTL Serial Converter](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/e95c9100-8e1c-4050-9e9c-4e4b2a65a497)

* WT32-ETH01 Ethernet Module with ESP32-WROOM processor and onboard LAN7820 Ethernet module 
* MCP23017 16-bit I/O Expander (Multiplexer) -- used for all digital input and outputs because the WT32-ETH01 only provides three usable GPIO pins. 
* 5V 2 Relay Module for the outputs 
* FT232RL 3.3V 5.5V FTDI Mini USB to TTL Serial Converter, because the WT32-ETH01 does not provide serial reprogramming onboard. This is only needed for reprogramming if communication via the network is lost for some reason, and it would be possible to connect using headers, but that is inconvenient in the location of this system and not an expensive addition.
* Battery backup charging, switchover and sensing as described in 'Power supply options' below 

Power comes from the existing 19VAC transformer. 

This solution makes for a rather crowded (but viable) board layout, but is viable and meets all the requirements. It can use WiFi when not in the metal box.  