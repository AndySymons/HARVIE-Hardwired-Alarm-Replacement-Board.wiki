![WT32-ETH01 Ethernet Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/cc59d0e6-dcc3-46b8-9c7f-a51528e609b2) ![MCP23017 16-bit I:O Expander](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/aea0ee45-b26d-41b7-8dc9-5310433a2503) ![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/0435f69b-04e2-47e8-b99a-1fbf023083ea) ![FT232RL 3 3V 5 5V FTDI Mini USB to TTL Serial Converter](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/e95c9100-8e1c-4050-9e9c-4e4b2a65a497)

* WT32-ETH01 Ethernet Module with ESP32-WROOM processor and onboard LAN7820 Ethernet module 
* MCP23017 16-bit I/O Expander (Multiplexer) -- used for all digital input and outputs because the WT32-ETH01 only provides three usable GPIO pins. 
* 5V 2 Relay Module for the outputs 
* FT232RL 3.3V 5.5V FTDI Mini USB to TTL Serial Converter, because the WT32-ETH01 does not provide serial reprogramming onboard. This is only needed for reprogramming if communication via the network is lost for some reason, and it would be possible to connect using headers, but that is inconvenient in the location of this system and not an expensive addition.
* Battery backup charging, switchover and sensing as described in 'Power supply options' below 

Power comes from the existing 19VAC transformer. 

This solution makes for a rather crowded board layout, but it fits on the larger sized master matrix board if no battery backup circuitry is required. Then it meets all the requirements.

### Notes
1. My WT32-ETH01 came with the headers already soldered on the wrong way up (not without headers as pictured) - i.e. on top of the board pointing upwards rather than under the board pointing down as I needed them for mating with two rows of female headers that act as a socket mounted on the matrix mother board. I unsoldered them and soldered new ones pointing down. If possible, order with headers in the right orientation or without headers! 
1. My FT232RL module came with an angled header on top of the board (as pictured). I wanted a straight header pointing down for mating with a female header that acts as a socket mounted on the matrix mother board. I unsoldered them and soldered new ones pointing down. If possible, order with headers in the right orientation or without headers! 
1. The FT232RL module has no mounting holes. The header / plug acts as a support on the back end; I glued two nylon screws near the corners at the front end to facilitate fixing to the matrix mother board. 
1. MCP23017 16-bit I/O Expander came without headers. I soldered some on, but found a design flaw: the double header at the end is not on the same 0.1 inch grid as the long header on the side! I solved this (inelegantly) by replacing the double header with a single (each pair is connected together so there is not reason to have a double!), taking the plastic skirt off, then bending the pins with pliers so that they are correctly aligned with a female header socket mounted on the matrix mother board. 
