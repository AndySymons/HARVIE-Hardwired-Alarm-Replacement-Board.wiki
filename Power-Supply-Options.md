## The existing system

The current system uses a 21V AC transformer and a 12V lead-acid battery, presumably with a circuit to charge the battery and to provide a regulated 12V supply from the 21V normally, or from the battery when the mains fails. With no schematic, I do not know how the charging works or how the switchover occurs. The board has no relays, so it is presumably electronic. 

## Common to my processor and Ethernet solutions 

The new design will require 
- 12V for the 'auxiliary' power supply (sirens etc.) off the board 
- 5V for the processor, Ethernet adapter and relay board 
- 3V3 for the processor and Ethernet adapter chips 

All my solutions have  
- 3V3 power regulators included on the processor and Ethernet adapter modules. They thus have independently regulated supplies to the chips
- A relay board with 5V relays but that accept 'low triggers' -- i.e. a 3V3 chip s sufficient to pull the input to ground to turn on the relays, and will not be damaged n the process
- A DC-DC 12v-5V regulator for the 5V supply. 

In short, the only power input required is 12V DC. 

I observe further that the 5V regulator already has smoothing and it takes a few seconds for the 5V side to drop after the 12V input is removed. That means that the processor and Ethernet adapter can survive a short 'glitch' in the 12V supply during switchover to battery backup. The auxiliary 12V supply is not sensitive to short glitches -- that would only cause a brief interruption to the siren or strobe.      

## Should this 12V supply have a UPS or battery backup? 

A number of options present themselves. 

1. No. Do not provide any UPS or backup. The unit will stop working after a couple of seconds. That might be enough time to send a farewell message, but not to keep the alarm working.   
1. Put a simple 12V lithium battery mini-UPS between the 12V power supply and the board. Lithium ion-based uninterruptible power supplies are smaller, cheaper, and allegedly more reliable and longer-lasting than lead-acid systems. They are readily available with ratings around 1-2Ah, which is enough to run the system for a few hours. If that is enough, then that is an easy option. However, the simple units do not provide any external warning if the battery needs replacing or tell the system it is in battery mode. They only have an LED on the box.
1. As 2, but add a DIY battery test facility and a sensor that indicates when the external power is off. 
1. Use the existing 12V lead-acid battery as as backup. Larger UPSs and battery backup systems still use lead-acid gel batteries. Lead-acid batteries do not last as long but can provide power for a longer time -- the 2-3 days recommended by the alarm industry. Scantronic recommends a 7Ah battery (pretty much the industry norm), to keep the system running for at least 48 hours. This variant is a simple constant current charging circuit combined with diodes that ensure continued power from the battery when the mains supply fails. This is quite likely what Scantronic had. It is a simple matter to incorporate a DIY battery test facility and a sensor that indicates when the external power is off -- perhaps improving on what Scantronic had. 
1. A fourth variant uses the lead-acid battery but has a more sophisticated battery charging circuit, suitable for all charge levels, and a relay-based switchover. 




(more to follow) 

 