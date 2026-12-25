## Signature FDBAR
- **Signature 0x0FF0A55A** denotes the device has a valid descriptor and is therefore should operate in Descriptor mode
    - An invalid signature will cause the system to operated in non-descriptor mode (if supported), or just to not boot
        
- **Signature offset** is located at 0 on ICH8, ICH9, and ICH10
- In PCH it has been moved to **0x10** and bytes 0 thru 0x0F are Reserved
## Descriptor Map FLMAP0 - FLMAP1
This provides the pointers to other subsequent sections and contain info of how many SPI flash are present.
## Component
Contains more info about the particulars of the SPI flash chip that are used like clock frequencies, Flash invalid instructions etc 
## Region 
this says where the flash descriptor starts, where the BIOS region starts, CSME, GbE, Platform data, Embedded Controller etc ...

-  Each **FLREG** register (0–5) has a base and a limit, each corresponding to the range of that particular region:
	  - **FLREG0** = Flash Descriptor
	  - **FLREG1** = BIOS
	  - **FLREG2** = CSME
	  - **FLREG3** = GbE
	  - **FLREG4** = Platform Data
	  - **FLREG5** = Embedded Controller

To keep it simple FLREG0-5 are whats inside the flash descriptor, the datas are then exposed through FREG0-5 registers.
## Master
This defines what SPI bus masters are allowed to write to other regions of other devices like CPU write to ME or GbE to EC that has each its SPI-bus master.

This is the first bit of flash write access control.
## Soft straps
Allows for reconfiguration of hardware functionality without having to reconfigure the hardware.
## OEM section
256 bytes for the OEM to use however they want `*CH` doesnt read the OEM information.
## Descriptor Upper MAP
this describer where we can find the Management engine VSCC table Vendor Specific Component Capabilities (How SPI flash chips can be used with the ME)
## Management engine VSCC table
Contains the JEDEC ID of the flash chip that identifies the vendor and device ID of the SPI serial Flash. And also describes attributes that can be used for SPI partition (notion of upper and lower SPI partition)

![](../../Files/Attachments/Pasted%20image%2020260216151322.png)

## In-flash registers vs in-memory copies

video : https://www.youtube.com/watch?v=yHcmvLV3oxE

The region that the flash descriptor describes are :
![](../../Files/Attachments/Pasted%20image%2020260216134330.png)


- The fields of the Flash Descriptor used to be documented fully in the I/O Controller Hub datasheets
- In the Platform Controller Hub datasheets, however, the Descriptor offsets and registers are no longer described
- They have been moved into Intel "Codename SPI Programming Guide" documents which are Intel Confidential
- You can get them with an Intel Business Portal account (which requires signing an NDA)
- Or you can find leaked copies of some of them on the internet 
- We'll use this ICH10 diagram as an example

![](../../Files/Attachments/Pasted%20image%2020260216134849.png)

- **Signature 0x0FF0A55A** denotes the device has a valid descriptor and is therefore should operate in Descriptor mode
    - An invalid signature will cause the system to operated in non-descriptor mode (if supported), or just to not boot
        
- **Signature offset** is located at 0 on ICH8, ICH9, and ICH10
- In PCH it has been moved to **0x10** and bytes 0 thru 0x0F are Reserved

Despite the fact that these data structure are not documented we know that the Flash descriptor structure is read by the ICH/PCH at power-on to populate and expose some of the information via RO registers.

So the hardware reads from the flash chip at offset 0 parses the data structure and maps some of them into the SPIBAR MMIO registers 

![](../../Files/Attachments/Pasted%20image%2020260216145023.png)

the FREG is the MM copy in the SPI bar region with the region base and limit that are pulled from the SPI flash chip descriptor (RO).
