*** Work in progress ***

This project was for a family member, whom I shall call 'the client', who does not live close to me, so opportunities to survey, measure etc. were limited compared with doing a project in my own home. The challenge was to re-use the existing hardwired alarm sensors, but connect them to Home Assistant, where they will be integrated into Alarmo, along with a number of wireless sensors. 

I came up with several different designs, mostly viable but with various pros and cons. _If you want a quick read go straight to the Summary of Solution Pros and Cons_    

# The existing system

The home was already fitted with a Scantronic 9651 alarm system that the previous owner of the house had installed. It is evidently some years old, but still operational. An undated installer's note details six connected zones, but inspection revealed that all 8 are connected.  

It comprises 
* A Scantronic 9651EN-41 control box
* A Scantronic AE-2 76R radio receiver (for 868.6625 MHz wireless sensors)
* One Scantronic 9941 LCD keypad (that is the one without the tag proximity reader)
* A combined strobe and siren unit on the front of the house whose (make and model unknown at the time of writing). 
No optional Scantronic 'communicator' (a box for making notifications via a landline) is present.   

![Fig 1](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/4c3e1e1a-600e-4811-9e33-479538579b60)

The requirement was to use the existing sensors, anti-tamper circuits and alarm sounder (siren plus strobe) but interface them with Home Assistant to make it easier to program and to expand the alarm system with further wireless door, window and motion sensors, including those from surveillance cameras where applicable. 

# Alternatives considered

I considered the [Konnected Alarm Panel Pro 12-Zone Conversion Kit](https://konnected.io/products/konnected-alarm-panel-pro-12-zone-kit). It has a similar function and is integrated into Home Assistant using ESPHome. 

![Screenshot 2024-05-20 at 20 46 54](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/4e7bfc5c-f109-4315-bd72-419634a1f751)


I have not tried one, but 
1. The sales description focuses on working in parallel with the existing system, basically just monitoring it, whereas my client wanted to fully integrate is into Home Assistant   
1. It adds to the existing system, which entails wiring for every zone between the existing box and the Konnected board. 
1. It does not come in a housing of its own, so one would have to be procured
1. It does not include re-use of the existing battery backup. They advise procuring a Lithium UPS, which would have a shorter working time (more on UPS versus battery backup later)  
1. It is quite pricey 
1. It was anyway not available at the time I wanted it

To me, it seems to leave a lot of DIY for a rather high price and partial functionality. 

There are cheaper boards available from Konnected for 6 zones, and similar unbranded boards from China like [this one](https://www.ebay.co.uk/itm/265116509921), for example, but they do little more than put an ESP32 development board on a mother board with terminals ... and I can do that myself! 

![332183401-441fbc23-b2ea-4003-a135-8d530f288a76](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/57a8560c-e8fa-47b5-8851-78e9e09c9f81)

 
Making the board myself gave me the opportunity to make my board exactly the same size, and with the same connections, as the existing board. That would enable me to just swap the board, reconnecting the wires as before. 

The only 'problem' is that the original alarm has a metal box, so WiFi would not work work well if the board were inside. My first design therefore put the 'real board' outside but nearby the Scantronic control box, in a separate plastic enclosure and connected by a multicore 'umbilical cord' to a surrogate for the original board in the control box that simply acts as a cable connector. I eventually opted for Ethernet connection, making this unnecessary. I will return later to other reasons to connect an alarm system by Ethernet rather than WiFi. 

# Design objectives

The overall objective was to replace the PCB in the Scantronic control box with one that fits in the same position with the same connection locations as the original. It should reproduce as many of the functions of the original as were actually in use. 
These include:   
* **All eight CCL zone circuits** (they all seem to be used even though the installer’s notes only list six). 
* **The ‘global AT’ anti-tamper loop** (shared by all the sensors)  
* **The ‘tamper return’ (TR)** (for the strobe and siren anti-tamper circuits)
* **Two of the three original outputs**. Only one was in use, with two wires, probably the strobe and siren together -- so now I can separate them.
* **The original radio receiver** for a wireless sensor. It is an independent box next to the main box, and it presents to the main box simply as a CCL zone, so why not keep it?
* **The existing lead-acid battery backup and transformer**, with automatic switchover, and sensors showing the battery level and whether it is running on the backup   
* **Connection by Ethernet** preferred, with WiFi as an option (see discussion below)
* **Ability to reprogram**, should communication be lost, by a simple USB connection from a computer running ESPHome Dashboard and a processor flasher -- fiddling with headers or having to disconnect the alarm circuits before re-flashing is not acceptable. 

The design objectives exclude:  
* **The internal loudspeaker**. The control box is in the loft so the loudspeaker cannot be heard anyway. It would be possible to add an audio amp to an analogue output, but does not seem worth the effort because events will be monitıored in Home Assistant, and new wireless audio alarms can be easily added via Home Assistant if required.
* **The alarm box lid anti-tamper switch**. The original system has a microswitch on the board with a proprietary coiled spring pressing against the lid. It cannot be bought off the shelf. It would be easy enough to unsolder the original and re-use it, or attach a microswitch with a roller lever elsewhere,  but I did not see the need in this case because the box is in the loft, so it would be impossible to reach it (even if you knew where it is) without triggering several of the other sensors first. 
* **The Scantronic keypad**. To include it would mean having to crack the proprietary serial data protocal. It is theoretically possible, but the client had no great interest in re-using this keypad, so it was not attempted. With Alarmo one can use a mobile phone running Home Assistant and/or a Zigbee keypad such as Develco.    
* **The Scantronic 'communicator' option**. None was not present in the existing installation anyway, and notifications to mobile phones can be easily set up with Alarmo. Like the keypad option, one would have to crack the proprietary parallel data protocol to re-use this. It is theoretically possible, but the client had no interest at all in alerts via the landline, so it was not attempted.    

# Solutions

I so far came up with no fewer than six different solutions, which I summarise below and will detail on other pages soon. 


| S | Processor  | Serial  | Ethernet     | I/O MUX  | Output     | Full req | Issues | Viable now |
| - | ---------- | ------- | ----------   | -------- | ---------- | -------- | ------ |----------- |
| 1 | DevkitC    | onboard | AZ-D W5500   | MCP23017 | 5V 2-Relay | No       | Issue  | No         |
| 2 | WT32-ETH01 | FT232RL | onboard      | MCP23017 | 5V 2-Relay | Yes      | None   | Yes        |
| 3 | S2 Mini    | onboard | USR-E1 W5500 | None     | 5V 2-Relay | Yes      | Issue  | No         |
| 4 | S2 Mini    | onboard | LAN8720      | None     | 5V 2-Relay | Yes      | Issue  | No         |
| 5 | WROOM-32D  | onboard | LAN8720      | MCP23017 | 5V 2-Relay | Yes      | Issue  | No         |
| 6 | WROOM-32D  | onboard | USR-E1 W5500 | MCP23017 | 5V 2-Relay | Yes      | None   | Yes        |


All Solutions 1 have the option to add backup battery management -- that is covered in a separate chapter 'Power supply options'. 

## Solution 1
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

 
## Solution 2 
![WT32-ETH01 Ethernet Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/cc59d0e6-dcc3-46b8-9c7f-a51528e609b2) ![MCP23017 16-bit I:O Expander](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/aea0ee45-b26d-41b7-8dc9-5310433a2503) ![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/0435f69b-04e2-47e8-b99a-1fbf023083ea) ![FT232RL 3 3V 5 5V FTDI Mini USB to TTL Serial Converter](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/e95c9100-8e1c-4050-9e9c-4e4b2a65a497)

* WT32-ETH01 Ethernet Module with ESP32-WROOM processor and onboard LAN7820 Ethernet module 
* MCP23017 16-bit I/O Expander (Multiplexer) -- used for all digital input and outputs because the WT32-ETH01 only provides three usable GPIO pins. 
* 5V 2 Relay Module for the outputs 
* FT232RL 3.3V 5.5V FTDI Mini USB to TTL Serial Converter, because the WT32-ETH01 does not provide serial reprogramming onboard. This is only needed for reprogramming if communication via the network is lost for some reason, and it would be possible to connect using headers, but that is inconvenient in the location of this system and not an expensive addition.
* Battery backup charging, switchover and sensing as described in 'Power supply options' below 

Power comes from the existing 19VAC transformer. 

This solution makes for a rather crowded (but viable) board layout, but is viable and meets all the requirements. It can use WiFi when not in the metal box.  

## Solution 3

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

## Solution 4

![WEMOS Lolin S2 Mini development board](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/bf178e17-c9db-4aa5-883c-300a6f3c21e7)  ![Youmile LAN8720 Ethernet module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/8f325b3a-bd11-4a91-a7ae-3b8fae4e9491) ![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/1c23f33f-328a-4f2d-bda9-05d94d69d546)

This is the same as solution 3, with the Lolin S2 Mini ESP32-S2 processor, except that is uses the 
* Youmile LAN8720 Ethernet module

... instead of the USR-E1 W5500. I thought that the more established LAN8720 was perhaps more likely to work with ESPHome than the newer W5500, which is also the only one that usesSPI rather than RMII to connect to the processor. Sadly I was wrong. This configuration fell down at the compile stage. Apparently a missing library element. It seems that the ESP32-S2 is the immature interloper in ESPHome.  
I raised an issue on GitHub, but until it is fixed, Solution 4 is not viable.   

## Solution 5 
![NodeMCU ESP32-WROOM-32D Development Board](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/23c9b4ed-1ca1-451c-8ff9-bca799c99e4c) ![MCP23017 16-bit I:O Expander](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/1e15201d-e344-418b-b6d3-e0dd4d5239c6) ![Youmile LAN8720 Ethernet module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/e5d7b98d-196d-4f9d-882f-809782319df9) ![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/b5449abd-ee29-44b8-97f4-47b7f4882463)

* NodeMCU ESP32-WROOM-32D development board 
* MCP23017 16-bit I/O Expander (Multiplexer) -- used for all digital input and outputs because the WT32-ETH01 only provides three usable GPIO pins. 
* Youmile LAN8720 Ethernet module
* 5V 2 Relay Module for the outputs 
* Battery backup charging, switchover and sensing as described in 'Power supply options' below 

In other words, a combination of the processor from solution 1 (not ESP32-S2), the I/O expander from Solution 2 (to overcome the pin limitations) and the Ethernet module from Solution 4 (more likely to work with ESP32D?). It would lose space compared with Solution 2 by having a separate processor boards, but make it up again by not needing the FTDI card (the NodeMCU ESP32-WROOM-32D has serial programming via USB).  

Sadly, this one failed due to what looks like another ESPHome issue "ETH Driver instal error". I will report it on GitHub, but until there is a resolution, this solution will not work. 


## Solution 6 

![NodeMCU ESP32-WROOM-32D Development Board](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/23c9b4ed-1ca1-451c-8ff9-bca799c99e4c) ![MCP23017 16-bit I:O Expander](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/1e15201d-e344-418b-b6d3-e0dd4d5239c6) ![USR-E1 W5500 Ethernet Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/55524bc0-6da5-4ce0-be32-e2775bd54203) ![5V 2 Relay Module](https://github.com/AndySymons/Scantronic-9651-Hardwired-Alarm-Replacement-Board/assets/14819812/b5449abd-ee29-44b8-97f4-47b7f4882463)

This is as Solution 5 except for the use of the USR-E1 W5500 Ethernet module. This one did work! 

The NodeMCU ESP32-WROOM-32D has a few more available I/O pins than the DevkitC but the W5500 SPI interface uses six, so there are still not enough left for all inputs and outputs unless the I/O expander is used. It is however possible to put the output relays directly on the board, so there are several spare inputs available and a few more outputs, should more be required. 

As the USR-E1 W5500 Ethernet module is smaller than the Youmile LAN8720, the board is slightly less crowded. 
The NodeMCU ESP32-WROOM-32D and USR-E1 have single headers, making wiring easy. 


# Summary of Solution pros and cons 

The clear winner now is Solution 3, because it meets all the requirements and works. I would prefer Solution 2 if it were viable, because it is the simplest and most compact, closeşy followed by Solution 4 for the same reason. Solution 1 was also simple, but not suitable if battery backup monitoring or re-programming without disconnecting the alarm circuits is required. 

There is little difference in cost between the solutions. Other combinations of the solution parts are possible, but these are those that I built and tested, at least in the lab. 
 

# In-box or external control unit / Ethernet or WiFi?   

Any of the above Solutions can be constructed on a board the fits in the original Scantronic box or placed in a separate box outside. The Scantronic control box allows for bigger cards than the original fitted in this location. Apparently some Scantronic models use the larger board, but I do not know which ones. So space is no reason to put the board outside. 

The only reason to have it outside is to ensure a strong WiFi signal. The downside is you need an extra enclosure (in plastic), somewhere to put it (with good WiFi reception) and an umbilical cord to connect it to the existing control box. I did this by creating a dummy board to put inside the box that replicates the existing connections and transfers them to the umbilical cord. 

When I did this (with Solution 1) I was not using the battery backup either, so the original box became no more than a glorified junction box. If that is the case, then you might as well take away the original box and put the new plastic box in its place.  

There are a few arguments for preferring Ethernet as a connection option. At first it was just the fact that a WiFi radio will not work inside a metal box — hence the plastic box and umbilical cord scenario. but there are more: For an alarm system, Ethernet will be more reliable and more secure. You do not want to be stuck with a dodgy WiFi when you need to disarm the system to get into the house, and you do not want a clever burglar somehow turning off or jamming the WiFi. Ethernet would give the alarm box a direct connection to the router (which should have its own UPS) and thence to the Home Assistant server (ditto). 

So, if the new replacement board goes in the old box the only addition is an Ethernet cable fed in the back with the other wires. Once the box is closed it looks the same as before. Actually, if you are building from scratch you could do worse than buy an empty scantronic box, which can be bought on eBay for around £10.

# Power supply options

The current system uses a 21V AC transformer input and a 12V lead-acid battery, presumably with a circuit to charge the battery and to use it if the mains goes off. 

There are two power supply options, which can be combined with Solutions 2 or 3 above. They all start with a 12V supply, but Solution 1 has no spare pins for the additional sensors.    
1. Re-use the existing 19V transformer and battery backup 
2. Replace the existing system with a modern Lithium battery UPS.   

Lithium ion-based uninterruptible power supplies are smaller, cheaper, and allegedly more reliable and longer-lasting than lead-acid systems. They are readily available with ratings around 1-2Ah, which is enough to run the system for a few hours. If that is enough, then that is an easy option. However, there would be no battery level or battery mode indicators in Home Assistant. 

Larger UPSa and battery backup systems still use lead-acid gel batteries. Scantronic recommends a 7Ah battery (pretty much the industry norm), to keep the system running for at least 48 hours. This solution will have its own page shortly!  

 