As in we said in architecture 2001 to learn about port I/O we have to learn about chipset documentation not intel software manual [Port IO](../OS%20internals/Port%20IO.md).

the old one :
![](../../Files/Attachments/Pasted%20image%2020260205044642.png)

- this is a hardware model of the mobile 4-Series chipset and its logical relation to the CPU
- Specialized chips integrated into the motherboard that interface the processor to system components
- two component make up the chipset the memory controller hub MCH and the I/O controller hub ICH.
- these components are configured by the CPU during boot in the BIOS.

In this arch the MCH was called the north bridge and the ICH south bridge.

This architecture changed because the interface between MCH and ICH was a bit of a bottler neck, so intel took stuff from the ICH to the MCH and from the MCH to the processor.

for 
- Bottleneck reduction
- memory controller moved into the CPU
- the GPU too
- The northbridge was essentially eliminated to form a single component PCH
- the most important was to move high are bottleneck closer to the CPU which has the fastest clock on the system.
#### Modern architecture

![](../../Files/Attachments/Pasted%20image%2020260205045551.png)

this makes use of a platform controller hub with a faster DMI2 x4 interface so less bottleneck and more data can pass to the interface.
#### Platform controller hub PCH
We will focus on the components that are attached to the PCH, its where BIOS is stored, firmware etc 

deeper in the PCH :

![](../../Files/Attachments/Pasted%20image%2020260205045933.png)

there we care about the SPI, Intel display interface, LPC/Firmware hub interface. these in the picture correspond pines that are available in the CPU when looking on a particular chip
#### 4th Gen CPU
![](../../Files/Attachments/Pasted%20image%2020260205050451.png)
#### 6th gen 
these are introduced multi-chip package where they took the PCH and glue it to the CPU

![](../../Files/Attachments/Pasted%20image%2020260205050652.png)
#### 8th
![](../../Files/Attachments/Pasted%20image%2020260205050717.png)
#### 10th
![](../../Files/Attachments/Pasted%20image%2020260205050740.png)

there there is always some bottleneck since the CPU and PCH doesn't form the same chip a DMI is always present
#### Atom series
Intel does make proper system to the chip more used in embedded systems then laptops etc and there you really have everything inside the same hardware unit connected through internal BUS:

![](../../Files/Attachments/Pasted%20image%2020260205050939.png)
## Terms
- (G)MCH = (Graphics and) Memory Controller Hub. (First there was the MCH, then when Intel added integrated graphics, it turned into a GMCH.)
- ICH = IO Controller Hub
- PCH = Platform Controller Hub
- SOC = System on a Chip

## Summary

- **DRAM Controller / Host Bridge PCI "Device IDs"** can be found in MCH or CPU datasheets
  • This device will sometimes be used to find SPI flash programming registers

- **LPC Controller PCI "Device IDs"** can be found in the ICH, PCH, or CPU's "IO" "specification update" datasheets
  • This device will be used to find SPI flash access control registers

- These two device IDs together provide all the information we need for identification of hardware for BIOS security checks
