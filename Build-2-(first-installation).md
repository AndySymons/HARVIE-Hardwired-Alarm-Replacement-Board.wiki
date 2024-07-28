This was the first build actually used. It is based on candidate solution 2 without battery backup or the KELLY keyboard interface because the target location did not require either of these. 

# Physical layout
![4A3C260A-B82A-40A0-968A-5242DF82FDE2_1_105_c](https://github.com/user-attachments/assets/ce5b9e8c-a727-4de3-83ed-1e1587f66d00)

# Block schematic 
![240726 HARVIE Solution 2](https://github.com/user-attachments/assets/0b6d28e3-8bda-43d0-a0ff-4b09e9be4f01)

... or downlaod as PDF
[240726 HARVIE Solution 2.pdf](https://github.com/user-attachments/files/16404134/240726.HARVIE.Solution.2.pdf)

# Circuit narrative 
### Power 
The AC input (top left) is from the original 19V transformer in the Scantronic control box. This is rectified with a 2A full bridge rectifier but without smoothing. I measured 25V RMS. The exact voltage here is unimportant as the regulators will accept up to 40V. 

The regulators are both of a very cheap type (£6.99 for five on Amazon). I found them quite robust, and able to withstand a short-circuit on the output even though the spec on Amazon does not say this.

The 12V supply is for 'Auxiliary' devices, i.e. sirens and strobes. Although the regulators are short-resistant, I know them to be less tolerant of inductive loads. Since the precise capacitive or inductive nature of the load is not known, I took the precaution of adding both a non-return diode and a flyback diode for each output (after the relay). 

The 5V supply is for the processor, I/O expander (MUX) and relay board. The processor board has its own on-board regulator for the processor 3V3 supply. The I/O expander tolerates a range of voltages (up to 12V) and the relay board operates from 5V.
Note that the 5V supply is not connected to the FTDI board because that is power from the USB connection.  

I indicate the 12V circuits with red and black, the 5V circuit with pink and blue for clarity. However, while the grounds could be separate, they are connected together in my case because the regulator input and output grounds are connected together.   

 

