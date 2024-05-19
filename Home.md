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

The ultimate objective was to replace the PCB in the Scantronic control box with one that fits in the same position with the same connection locations as the oroginal. It should reproduce as many of the functions of the original as were actually in use. This includes  
* All eight CCL zone circuits (they all seem to be used even though the installer’s notes only list six). 
* The ‘global AT’ anti-tamper loop for the sensors 
* The ‘tamper return’ (TR) for the sounder 
* Two of the three original outputs (actually only one was in use, with two wires -- probably the strobe and siren together, so now I can separate them). 
* The original radio receiver for a wireless sensor. It is an independent box next to the main box, and it presents to the main box simply as a CCL zone, so why not keep it?
* The existing lead-acid battery backup and internal transformer, with automatic switchover, and sensors showing the battery level and whether it is running on the backup   

It doe not include:  
* The internal loudspeaker. The box is in the loft and it cannot be heard anyway. It would be possible to add an audio amp to an analogue output, but does not seem worth the effort. New wireless audio alarms can be easily added via Home Assistant. 
* The alarm box lid anti-tamper switch. The original system has a microswitch on the board with a proprietary coiled spring pressing against the lid. It cannot be bought off the shelf. It would be easy enough to unsolder the original and re-use it, or attach a microswitch with a roller lever elsewhere,  but I did not see the point because the box is in the loft, so it would be hard to reach it without triggering several of the other sensors, and anyway the critical power connection is now outside the box. 
* The existing keypad. One would have to crack the proprietary serial data encoding to re-use this. It is theoretically possible, but the client had not great interest in re-using this keypad, so it was not attempted.   
* The communicator option. None was not present in the existing installation anyway, and notifications to mobile phones can be easily set up with Alarmo. Like the keypad option, one would have to crack the proprietary parallel data encoding to re-use this. It is theoretically possible, but the client had no interest at all in alerts via the landline, so it was not attempted.    



# Power system

The current system uses a 21V AC transformer input and a 12V lead-acid battery, presumably with a circuit to charge the battery and to use it if the mains goes off. However, the battery is probably due for replacement anyway and I would need to build my own charging circuit. Lithium ion-based uninterruptible power supplies are smaller, cheaper, more reliable, longer-lasting and can be bought off the shelf. So I did that, and put in a higher rating that then original <numbers>. Mine is in the loft, so disconnecting it is not a concern because it would be hard to reach it without triggering several of the other alarms. If you are putting one in a more accessible location you might want to consider putting it in a box with an anti-tamper switch, and connect it to a spare input on the ESP32. 



