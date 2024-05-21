
![WEMOS Lolin S2 Mini development board](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/bf178e17-c9db-4aa5-883c-300a6f3c21e7) ![USR-E1 W5500 Ethernet Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/55524bc0-6da5-4ce0-be32-e2775bd54203) ![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/1c23f33f-328a-4f2d-bda9-05d94d69d546)

* WEMOS Lolin S2 Mini development board -- with ESP32-S2 processor 
* USR-E1 W5500 Ethernet module
* 5V 2 Relay Module for the outputs 
* Battery backup charging, switchover and sensing as described in 'Power supply options' below 

Advantages: 
1. Less crowded design than Solution 2. I love the ESP32-S2 because it has plenty of 'clean' GPIO pins (unaffected by strapping etc) -- so no I/O expander is needed. It has an onboard USB connector for flashing -- so no separate FTDI board is needed, it has as small footprint (35 x 26 mm), and it is cheap! 
1. Simpler -- fewer components. 

Drawbacks:
1. The same problem with the W5500 Ethernet option on ESPHome occurred as in Solution 1. If this is fixed one day then this again becomes a viable option, but for now only works with WiFi.
1. To achieve the small footprint, the ESP32-S2 uses double headers, making the prototype board a little more difficult to construct. My solution is to use matrix board and stand the board off on a double header socket, so the wiring to the 'inside' pins can be soldered with the board out of the way, and pass under the board when it is re-inserted.
1. At the time of writing, ESP32-S2 for some unknown reason cannot be flashed with the ESPHome Web flasher. The solution is to use the Adafruit ESPTool for the first flash after downloading the bin file from ESPHome Web Step 1. A small but annoying inconvenience! After the first flash the S2 can be reprogrammed over WiFi or Ethernet using the ESPHome Dashboard as usual. 
