![DevkitC v4 processor board](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/e632dac3-70f3-498d-b956-35011bacc4a7) ![AZ-Delivery W5500 ethernet module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/f7c24208-8ace-4fa9-bf8e-6a78624d9984)![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/62486851-b6fe-4d35-8f3a-3f1dfac4dc6c)

* DevkitC v4 processor board (based on ESP32D) 
* AZ-Delivery W5500 ethernet module 
* 5V 2 Relay Module for the outputs 
* Power from a 12V source (with external UPS) and an onboard DC-DC converter to provide 5v to the above boards. The processor and Ethernet module each have their own 5v to 3v3 conversion. The relay is 5V powered with low-trigger inputs.  


![Hardwired Alarm Interface Project](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/788d25cf-78f0-47cf-9146-84489f373911) ![Hardwired Alarm Interface Project](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/33c72167-d578-4b7d-9c93-132d3eb35c5d)


Advantages:
None

Drawbacks: 
1. Due to the shortage of 'free' GPIO pins (not used as strapping pins or startup PWM output) it would not be possible to reprogram the processor from scratch by connecting to the USB with all the alarm circuits connected, because they pull to ground. Given the poor accessibility of the location in this case, that is a biggie! 
1. I could not get the W5500 Ethernet option working with ESPHome. I raised it as an issue with the ESPHome people but have not had a response, far less a fix, to date.    
1. It is not possible to include management of the battery backup because too few GPIO pins). 

 