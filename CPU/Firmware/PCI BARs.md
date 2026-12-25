![](../../Files/Attachments/Pasted%20image%2020260211132735.png)

- Base Address Registers points to the location where some Portion of the PCI device will be exposed to the rest of the system :
	- Device RAM, REGISTERS, Flash, ETC
- BARs are R/W and the BIOS program them to arrange the IO for this device within the overall memory map
- The header provides space for up to 6 BARs
- Each BAR is 32 bits wide by default to support 32 bit address space locations (used for things mapped inside of a 32 bit address range in the context of MMIO )
- Concatenating two 32 bit BARs provides 64 bit addressing capability (bars of 64 bit if we need to base something in the base address register at a location above 4GB)
## Base address for MMIO

![](../../Files/Attachments/Pasted%20image%2020260211133323.png)

* Actual base address is obtained by bitwise ANDing the value in bits 31:4 with 0xFFFFFFF0 (mask the low 4 bits) 
	* Actual base address = (BAR[x] & 0xFFFFFFF0) 
* A cleared bit 0 indicates this will be used for MMIO 
* 64-bit accessibility is provided by programming back-to-back BARs 
	* ((BAR[x] & 0xFFFFFFF0) + ((BAR[x+1] & 0xFFFFFFFF) << 32))¹ 
	* Meaning BAR[x] is the lower 32 bits, BAR[x+1] is the upper 32 bits
## Base address for PIO

![](../../Files/Attachments/Pasted%20image%2020260211133741.png)

* If Bit 0 is 1, then the Base Address will be an address in the port IO address space
* Base address is obtained by logically ANDing the value with 0xFFFFFFFC (mask the low 2 bits)
* PCI-SIG recommends that devices are mapped to memory rather than IO, because IO can be fragmented
# Representation

![](../../Files/Attachments/Pasted%20image%2020260211134006.png)
# BAR sizing
But how do we determine the address space limit of the TBD, how does the BIOS determine how big of a chunk it is and that it should reserve for this device.

The BIOS asks the device how many bytes the device needs how much it is going to be exposing the MMIO or PIO and the way that it requests this is by :

it writes all 1s in the 32 bit value of a bar if the device need to expose something to MMIO or PIO the device will return something not equal to all the 1 that the BIOS placed (if it didn't change than no space are needed to map) 

the bits set to zero translates that these are valid address bits that the BIOS can set, the device don't care about them when accessing his MMIO once deciding of the base address it gonna but it at. 
### Example:

![](../../Files/Attachments/Pasted%20image%2020260211135004.png)

* So a returned value of 0xFFF00000 -> you-may-set of 0x000FFFFF 
* Addressable range is offsets 0-0xFFFFF 
* So the total size is 0x100000 
* So you can also just think of the returned value as the two's-complement of the size
## Command register and address space access

![](../../Files/Attachments/Pasted%20image%2020260211135126.png)
