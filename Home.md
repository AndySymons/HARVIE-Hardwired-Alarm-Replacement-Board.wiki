# Introduction 

This project was for a family member who does not live close to me, so opportunities to survey, measure etc. were limited compared with doing a project in my own home. The challenge was to re-use the existing hardwired alarm sensors, but connect them to Home Assistant, where they are integrated into Alarmo, along with a number of wireless sensors. 

I came up with several different designs, mostly viable but with various pros and cons. _If you want a quick read go straight to the Summary of Solution Pros and Cons_

The home owner has a Tesla Powerwall power backup system for the whole house, so did not require the original Scantronic battery backup. I  nevertheless plan to design and test a battery backup solution for other installations as a separate project, *BARRY*.  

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

# Ethernet or WiFi?   

Any of the above Solutions can be constructed on a board the fits in the original Scantronic box or placed in a separate box outside. The Scantronic control box allows for bigger cards than the original fitted in this location. Apparently some Scantronic models use the larger board, but I do not know which ones. So space is no reason to put the board outside. 

The only reason to have it outside is to ensure a strong WiFi signal. The downside is you need an extra enclosure (in plastic), somewhere to put it (with good WiFi reception) and an umbilical cord to connect it to the existing control box. I did this by creating a dummy board to put inside the box that replicates the existing connections and transfers them to the umbilical cord. 

When I did this (with Build 1) I was not using the battery backup either, so the original box became no more than a glorified junction box. If that is the case, then you might as well take away the original box and put the new plastic box in its place.  

There are a few arguments for preferring Ethernet as a connection option. At first it was just the fact that a WiFi radio will not work inside a metal box — hence the plastic box and umbilical cord scenario. but there are more: For an alarm system, Ethernet will be more reliable and more secure. You do not want to be stuck with a dodgy WiFi when you need to disarm the system to get into the house, and you do not want a clever burglar somehow turning off or jamming the WiFi. Ethernet would give the alarm box a direct connection to the router (which should have its own UPS) and thence to the Home Assistant server (ditto). 

So, if the new replacement board goes in the old box the only addition is an Ethernet cable fed in the back with the other wires. Once the box is closed it looks the same as before. Actually, if you are building from scratch you could do worse than buy an empty Scantronic box, which can be bought on eBay for around £10. 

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

# Candidate Ethernet Solutions

I so far came up with no fewer than six different solutions, which I summarise below and detail on separate Wiki pages. 


| S | Processor  | Serial  | Ethernet      | I/O MUX  | Output     | Full req | Issues | Viable now |
| - | ---------- | ------- | ------------- | -------- | ---------- | -------- | ------ |----------- |
| 1 | DevkitC    | onboard | AZ-D W5500    | None(*)  | 5V 2-Relay | No(*)    | Issue  | No         |
| 2 | WT32-ETH01 | FT232RL | onboard       | MCP23017 | 5V 2-Relay | Yes      | None   | Yes        |
| 3 | S2 Mini    | onboard | USR-ES1 W5500 | None     | 5V 2-Relay | Yes      | Issue  | No         |
| 4 | S2 Mini    | onboard | LAN8720       | None     | 5V 2-Relay | Yes      | Issue  | No         |
| 5 | WROOM-32D  | onboard | LAN8720       | MCP23017 | 5V 2-Relay | Yes      | Issue  | No         |
| 6 | WROOM-32D  | onboard | USR-ES1 W5500 | MCP23017 | 5V 2-Relay | Yes      | None   | Yes        |

(*) The solution 1 prototype was built without an I/O multiplexer (expander) but if that were added it would meet the requirements in theory. There is however no point in doing that unless the issue with the Ethernet connection to the AZ-Delivery W5500 module is fixed.

Each solution is described on a separate page in this Wiki. 
All Solutions have the option to add backup battery management -- that is covered on a separate page 'Power supply options'. 

### Summary of Candidate Solution pros and cons 

All of these solutions _should_ be viable, but no fewer than four failed due to ESPHome Ethernet issues. The issues have been raised on GitHub, but there does not appear to be any capacity to fix them soon, so those solutions are not viable for now. 

If they were all viable, I would choose the simplest with the smallest board area - solution 3. Solution 4 is similar but the Ethernet module is a little bigger. Both these solutions use the S2, which does not require an additional I/O multiplexer because it has enough free pins, nor an FTDI board because it has a serial programming capability on board. 

The others are all similar in area and complexity. Solution 2 gains by having processor and Ethernet combined, but loses that again if an FTDI board is added to meet the requirement to be able to reprogram it simply. Still an attractive option.

Solution 6 has the simplicity that no double headers are used, so wiring is a little easier - and the USR-ES1 is compact. The others all include double headers due to inclusion of an Ethernet module with double headers (YouMile LAN8720, AZ-Delivery W5500), and/or the S2 Mini dev board. That is not a big problem for me, but might be a tie-breaker!

There is little difference in cost between the solutions. Those with more boards will be a few pounds more, but none of the boards is  expensive, even on Amazon one-day delivery in the UK. Direct order from China can be a bit cheaper for those with more patience! 

# Builds 

## Build 1
The first build was without the Ethernet interface on a separate board with an umbilical cord. I never actually installed it because I decided that a board-for-board replacement was a neater solution, Ethernet is in any case a more secure connection option, and I wanted the I/O unencumbered by the need to disconnect some circuits in order to program it. It thus contributed to refining the specification but was abandoned before installation. See the dedicated [build 1 page](https://github.com/AndySymons/HARVIE-Hardwired-Alarm-Replacement-Board/wiki/Build-1-(not-installed)) for details. 

## Build 2 
This was the first build actually used. It has a single board mounted in the Scantronic case and connected by Ethernet. It is based on candidate solution 2. See the dedicated [build 2](https://github.com/AndySymons/HARVIE-Hardwired-Alarm-Replacement-Board/wiki/Build-2-(first-installation)) page for details. 
   
 