This was the first build actually used. It is based on candidate solution 2 without battery backup or the KELLY keyboard interface because the target location did not require either of these. 


# Block schematic 
![240726 HARVIE Solution 2](https://github.com/user-attachments/assets/0b6d28e3-8bda-43d0-a0ff-4b09e9be4f01)

... or download as PDF
[240726 HARVIE Solution 2.pdf](https://github.com/user-attachments/files/16404134/240726.HARVIE.Solution.2.pdf)

# Physical layout
![4A3C260A-B82A-40A0-968A-5242DF82FDE2_1_105_c](https://github.com/user-attachments/assets/ce5b9e8c-a727-4de3-83ed-1e1587f66d00)


# Circuit description 

### Board size and terminal position 

This board was designed to replace the original Scantronic board, so it has the maximum dimensions that the original box can accommodate, board fixing holes in the corresponding positions, and terminals in the same positions as the original board, so that the wires could easily be transferred across one-for-one without fear of being too short or erroneously identified. 

The only exception is that the original board had just 8 zones (CCL1-8), but I added two more, so there is an extra 3-way terminal block for channels CCL9, CCL10, and GND in the same pattern as the original pairs, i.e. two CCL circuits to one GND. 

There are two unused I/O channels that could in principle be used for yet more inputs or outputs, but I needed neither and had no spare space on the board, so I left them unused.


### Power supply

The AC input (top left) is from the original 19V transformer in the Scantronic control box. This is rectified with a 2A full bridge rectifier without smoothing. I measured 25V RMS. The exact voltage here is unimportant as the regulators will accept up to 40V. The regulators include sufficient smoothing. 

The regulators are both of a very cheap type (£6.99 for five on Amazon). I found them nevertheless quite robust, and able to withstand a short-circuit on the output even though the spec on Amazon does not say this.

The 12V supply is for 'Auxiliary' devices, i.e. sirens and strobes. Although the regulators are short-resistant, I know them to be less tolerant of inductive loads. Since the precise capacitive or inductive nature of the load is not known, I took the precaution of adding both a non-return diode and a flyback diode for each output (after the relay). 

The 5V supply is for the processor, I/O expander (MUX) and relay board. The processor board has its own on-board regulator from 5V to  3V3 for the processor. The I/O expander tolerates a range of voltages (up to 12V) and the relay board operates from 5V.
Note that the 5V supply is not connected to the FTDI board because that is powered from the USB connection.  

I indicate the 12V circuits with red (Vcc) and black (GND), the 5V circuit with pink (Vcc) and blue (GND) for clarity. However, while the grounds could be kept separate, they are actually connected together in my case because the regulator input and output grounds are connected together. 

### Processor board

The WT32-ETH01 processor board has both an ESP32 processor and an Ethernet interface module. There are very few spare I/O ports, but the use of the I/O expander for all I/O means that only two are needed, for the I2C connection to the expander. 
Other than that, the board only requires power and the connections to the FTDI board and buttons (see below). 
Thus, the pins used are:


| Pin label | Function                  | Connected to            |
| --------- | ------------------------- | ----------------------- |
| 5V        | 5VB power input           | 5V power regulator OUT+ | 
| GND       | Ground                    | 5V power regulator OUT- |
| TX0       | Serial loader TX          | FTDI RX                 |
| RX0       | Serial loader RX          | FTDI TX                 | 
| EN        | Enable (low = reset)      | RST button              |
| IO0       | BOOT (low = load firmware | BOOT button             |
| IO14      | I2C SDA (data)            | I/O expander SDA        |
| IO15      | I2C SCL (clock)           | I/O expander SCL        |

That's all! 
    

### FTDI board, with BOOT and RST buttons 

This is optional, but the WT32-ETH01 does not have an on-board serial interface and I wanted to be sure to be able to reprogram the board _in situ_ if necessary. I therefore added this board and the BOT and RST buttons. Thus, a computer can be plugged into the FTDI board using a mini USB cable and the unit programmed with the help of RST and BOOT. 

Connections are as in the table above, plus GND. 

Vcc can be used to provide power to the processor, but I do not use it because it is simpler to keep the processor powered from the board in the usual way rather have jumpers to disconnect the processor's 5V power and connect its 3V3 power to the FTDI board.  

Note that the FTDI board voltage jumper must in any case be set to 3V3, not 5V, so that it provides the correct signal level to the ESP32 processor. 

### I/O expander (multiplexer) board

The end header is connects GND, 5V Vcc, SDA and SCL. SDA and SCL are connected to the processor boards as listed above.   
  
The side header is assigned to the inputs and outputs. They are all the same; the pin assignment is configured in the ESPHome config file, so can be arbitrarily assigned. I used them as follows: 
 
| Config pin | Board label | Connected to |
| ---------- | ----------- | ------------ |
| 0          | PA0         | CCL1         |
| 1          | PA1         | CCL2         |
| 2          | PA2         | CCL3         |
| 3          | PA3         | CCL4         |
| 4          | PA4         | CCL5         |
| 5          | PA5         | CCL6         |
| 6          | PA6         | CCL7         |
| 7          | PA7         | CCL8         |
| 8          | PB0         | CCL9         |
| 9          | PB1         | CCL10        |
| 10         | PB2         | TA1 Global AT |
| 11         | PB3         | TA2 Aux TA   |
| 12         | PB4         | Not used     |
| 13         | PB5         | Not used     |
| 14         | PB6         | OUT1        |
| 15         | PB7         | OUT2        |

OUT 1 and OUT 2 are connected to the relay board IN1 and IN2 respectively. They are taken low to turn on. 
All the inputs are connected to the appropriate terminals for external connection. They all have internal pull-ups and are normally held low by the alarm or tamper circuit. 
Note that the board labels for PBx are physically in the reverse order of PAx. 


### Relay board 

The relay board header has Vcc 5V, IN1, IN2 and GND. IN1 and IN2 are connected to OUT1 and OUT2 on the I/O mulitiplxer. 
The relay board output terminals are connected with the commons to ground and the normally open (NO) connections to the OUT1 and OUT2 terminals for external devices (protected by flyback diodes). The external devices are connected between the AUX 12V+ terminals and the outputs, so pulling the output to ground turns the device on. 
   
