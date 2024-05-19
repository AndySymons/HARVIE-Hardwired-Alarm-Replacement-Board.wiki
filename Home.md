# Introduction

*** Work in progress ***

This project was for a family member, whom I shall call 'the client', who does not live close to me, so opportunities to survey, measure etc. were limited compared with doing a project in my own home. The challenge was to re-use the existing hardwired alarm sensors, but connect them to Home Assistant, where they will be integrated into Alarmo, along with a number of wireless sensors. 

I came up with three different designs, mostly viable but with various drawbacks.  


# Requirement

The home was already fitted with a Scantronic 9651 alarm system that the previous owner of the house had installed. It is evidently some years old, but still operational. An undated installer's note details six connected zones, but inspection revealed that all 8 are connected.  

It comprises a Scantronic 9651EN-41 control box, a wireless sensor radio receiver, and one type  keypad and a combined strobe and siren unit on the front of the house (make and model unknown). The optional 'communicator' (a box for making notifications via a landline) is not present.   

<pic to follow> 

The requirement was to use the existing sensors, anti-tamper circuits and alarm sounder (siren plus strobe) but interface them with Home Assistant to make it easier to program and to expand the alarm system with further wireless door, window and motion sensors, including those from surveillance cameras where applicable. 

# Alternatives

I considered the [Konnected Alarm Panel Pro 12-Zone Conversion Kit](https://konnected.io/products/konnected-alarm-panel-pro-12-zone-kit). It has a similar function and is integrated into Home Assistant using ESPHome. I have not tried one, but 
1. The sales description focuses on working in parallel with the existing system, basically just monitoring it, whereas my client wanted to fully integrate is into Home Assistant   
1. It adds to the existing system, which entails wiring for every zone between the existing box and the Konnected board. 
1. It does not come in a housing of its own, so one would have to be procured
1. It does not include re-use of the existing battery backup. They advise procuring a Lithium UPS, which would have a shorter working time (more on UPS versus battery backup later)  
1. It is quite pricey 
1. It was anyway not available at the time I wanted it

To me, it seems to leave a lot of DIY for a rather high price and partial functionality. 

There are cheaper boards available from Konnected for 6 zones, and similar unbranded boards from China like this one[this one](https://www.ebay.co.uk/itm/265116509921), for example, but they di little more than put an ESP32 development board on a mother board with terminals ... and I can do that myself! 
 
Making the board myself gave me the opportunity to make my board exactly the same size, and with the connectors in the same place, as the existing board. That would enable me to just swap the board and reconnect the wires as before. 

The only 'problem' is that the original alarm has a metal box, so WiFi would not work work well if the board were inside. My first design therefore put the 'real board' outside but nearby the Scantronic control box, in a separate plastic enclosure and connected by a multicore 'umbilical cord' to a surrogate for the original board in the control box that simply acts as a cable connector. I eventually opted for Ethernet connection, making this unnecessary. I will return later to other reasons to connect an alarm system by Ethernet rather than WiFi. 

# Design objectives

The ultimate objective was to replace the PCB the Scantronic control box that would reproduce as many of the functions as were required in this situation. This includes  
* All eight CCL zone circuits (they all seem to be used even though the installer’s notes only list six). 
* The ‘global AT’ anti-tamper loop for the sensors 
* The ‘tamper return’ (TR) for the sounder 
* Two of the three original outputs (actually only one was in use, with two wires -- probably the strobe and siren together, so now I can separate them). 
* The original radio receiver for a wireless sensor. It is an independent box next to the main box, and it presents to the main box simply as a CCL zone, so why not keep it?
* The existing lead-acid battery backup and internal transformer, with automatic switchover, and sensors showing the battery level and whether it is running on the backup   



It doe not include:  
o	The internal loudspeaker. The box is in the loft and it cannot be heard anyway. It would be possible to add an audio amp to an analogue output, but does not seem worth the effort. New wireless audio alarms can be easily added via Home Assistant. 

o	The alarm box lid anti-tamper switch. The original system has a microswitch on the board with a proprietary coiled spring pressing against the lid. It cannot be bought off the shelf. It would be easy enough to unsolder the original and re-use it, or attach a microswitch with a roller lever elsewhere,  but I did not see the point because the box is in the loft, so it would be hard to reach it without triggering several of the other sensors, and anyway the critical power connection is now outside the box. 
In summary, the old alarm box is now nothing but an empty shell that serves as a junction box. This was convenient for me, but under other circumstances you could put the new controller in place of the old one and connect to it with Ethernet, replace the old unit with a smaller junction box in the same place (connecting to existing wires), or put the whole new controller in a new box and connect the existing wires to it (as Konnected does). 
Components
Both boards are standard fibreglass matrix ‘prototyping’ boards cut to size. 
Connector board
The connector board has PCB terminals arranged on one side the same as the original board and on the other side a straight line of 16 connectors for easy connection of the umbilical cord. The wiring simply connects the connectors together as required. 
Control board
The control board is about the same size, but I shaped it to fit a box I happened to have. It would fit on a board the same size as the original, if required despite the WiFi problem. 
It is designed to work with any external 12V power supply / UPS connected by barrel connector. 
It carries a 
1.	A 16-way connector strip for the umbilical cord. 
2.	A 12V to 5V power supply conversion module.
3.	An Expressif ESP32 Devkit V4 processor module.
4.	A 2-channel relay module. 
5.	A W5500 Ethernet interface module (optional).
Control board power management
The power supply is 12V external, including a UPS – which is cheap and easy to get for 12V. 
This is used directly to power the ‘auxiliary’ devices (siren and strobe). 
The processor, relay and the Ethernet modules require 5V and each have their own onboard converters for 3.3v  I use an adjustable 12V converter set to 5V because I had one, but of course any fixed 12V to 5V converter will be fine. Should be rated at least 1A.  
Control processor module
I used an Expressif ESP32 Devkit V4 because I happened to have one. Any ESP32 development board will do as long as it has an onboard power supply and access to most of the GPIO pins. 
An ESP8266 does not have enough GPIO pins. It could be used with an input matrix chip, but then it would be more expensive than an ESP32! 
Relay module
The original board just had open-collector power transistors rated at 500mA. I emulated this successfully on a breadboard, but determined that a heat sink would be needed to meet the full rating. Turns out it is cheaper to get a relay board. 
I settled for two channels even though the original box has three outputs, because the third output was not in use and I see no need for it. Most sounders have no more two channels – one for the siren and one for the strobe. 
Two channel relay boards with optocouplers and rated up to 10A are easy to find so that was the pragmatic solution. the load is then only limited by the power supply and cabling rating. Of course three single ones could be used or three on a 4-way board, but they would take up more space.
Ethernet module (optional)
I decided to put the controller in a plastic box so that it should work for WiFi, but I added an Ethernet card anyway as an option that may be considered more secure. WiFi and Ethernet cannot be used at the same time; the configuration file has to be modified and re-installed.  
If you do not want the Ethernet options, omit this board and all the wires to it!  
Control board external connections
The external connections are: 
•	12V DC power supply, for all modules and the external devices. Should be rated at least 2A and include or be connected via a UPS. 
•	The umbilical cord – a 16-core alarm cable rated at least 500mA. I doubled up on the power connections to the connector board, so it can actually support up to 1A. The old board was rated 500mA for auxiliary devices as well, so this is an upgrade.
•	RJ45 Ethernet port (optional). It is part of the Ethernet module so will be absent if you omit the module.
•	USB connector for programming (optional). 
(Re-)programming
YAML Code
To edit, manage and load the yaml configuration file, you need the ESPHome dashboard. Install that first if you do not already have it. After a new install it will need your WiFi credentials. 
To program your module for the first time: 
on the ESPHome dashboard, press ‘new device’. Give your alarm board device a name. Keep a copy of the encryption key when it is given to you. 
This process generates the first part Now add the re
Connection to the processor
A USB connection to the processor board will not normally be needed because the program can be loaded via WiFi (‘over the air’) or Ethernet as applicable. It will only be needed at all if you make a mistake in the config that causes the unit to lose connection. 
I added a USB socket on the outside of the box to make it easy to connect a computer without opening the box. It can be omitted if you are happy to open the box to attach the USB cable. Note that with my layout you need a micro-USB plug with 90-degree access because the connector strip is in the way for most straight plugs. 
Before the USB is connected, the 12V supply should be disconnected to avoid a conflict (though I am not sure this will be a real problem). The USB supply (1A) is enough to operate the processor, relay, and Ethernet modules for programming and testing, but will of course not operate the 12V auxiliary devices. 



# Power system

The current system uses a 21V AC transformer input and a 12V lead-acid battery, presumably with a circuit to charge the battery and to use it if the mains goes off. However, the battery is probably due for replacement anyway and I would need to build my own charging circuit. Lithium ion-based uninterruptible power supplies are smaller, cheaper, more reliable, longer-lasting and can be bought off the shelf. So I did that, and put in a higher rating that then original <numbers>. Mine is in the loft, so disconnecting it is not a concern because it would be hard to reach it without triggering several of the other alarms. If you are putting one in a more accessible location you might want to consider putting it in a box with an anti-tamper switch, and connect it to a spare input on the ESP32. 



