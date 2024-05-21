
![WEMOS Lolin S2 Mini development board](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/bf178e17-c9db-4aa5-883c-300a6f3c21e7)  ![Youmile LAN8720 Ethernet module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/8f325b3a-bd11-4a91-a7ae-3b8fae4e9491) ![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/1c23f33f-328a-4f2d-bda9-05d94d69d546)

This is the same as solution 3, with the Lolin S2 Mini ESP32-S2 processor, except that is uses the 
* Youmile LAN8720 Ethernet module

... instead of the USR-E1 W5500. I thought that the more established LAN8720 was perhaps more likely to work with ESPHome than the newer W5500, which is also the only one that usesSPI rather than RMII to connect to the processor. Sadly I was wrong. This configuration fell down at the compile stage. Apparently a missing library element. It seems that the ESP32-S2 is the immature interloper in ESPHome.  
I raised an issue on GitHub, but until it is fixed, Solution 4 is not viable.   