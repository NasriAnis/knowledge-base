### SPI Flash
SPI Flash is a type of non-volatile, small-form-factor flash memory that uses the Serial Peripheral Interface (SPI) protocol to communicate with micro-controllers and processors. Primarily used for storing firmware, bootloaders, and configuration data in embedded systems, it retains data without power and allows for fast reading, making it ideal for devices like SBCs, IoT gadgets, and routers.

- Intel ICH/PCH implements a SPI interface for the BIOS flash device.
- SPI is not just for the BIOS but also used to store information for peripherals. processors by the Management Engine ME, Gigabit Ethernet Gbe and others
- Typically SPI flash devices can be up to 16MB (2^24 bytes, because the SPI protocol Uses 24 bit addressing).
- SPI controller can support 1 or 2 devices for 32 MB maximum addressable space.

### SPI protocol Overview
The Serial Peripheral Interface (SPI) is a synchronous, 4-wire, full-duplex communication protocol widely used for short-distance, high-speed data transfer between micro-controllers and peripherals (sensors, displays, SD cards). It operates on a master-slave architecture, where a master controls data exchange using four lines: Serial Clock (SCK), Master Out Slave In (MOSI), Master In Slave Out (MISO), and Chip Select (CS/SS).

- SPI protocol can support data rates up to 100 MHz 
	-  Intel's implementation is configurable to operate between 20 MHz and 66 MHz

This looks very slow, but regardless intel abstract these hardware details and just provide with MMIO registers to peek/poke at and interact with the SPI flash storage simply.

- Intel abstracts most of the low-level SPI protocol from you, so the SPI is not a fully specified protocol.

- *SPI protocol is not a fixed standard* 
	- Different chips will support different commands 

- Intel defines a set of minimum requirements for a chip to support
	- Chips will generally support more than just that bare minimum 

- So we'll be covering Intel's implementation and interface to SPI, not really the SPI protocol itself Example can be seen in the ICH10 "Table 5-59 Hardware Sequencing Commands and Opcode Requirements"
### Intel SPI operating modes
Intel hardware can interact with SPI flash in a couple of ways. In the ICH8 intel added a new mode of operation for SPI flash chips connected to their hardware.

- Descriptor mode (modern)
	- Hardware reads a "flash descriptor" data structure at the beginning of the SPI flash and changes its behavior accordingly.

- Non descriptor mode
	- Removed on desktop platform w/ PCH
	- Lives in embedded intel Atom devices

![](../../Files/Attachments/Pasted%20image%2020260214072036.png)
### Memory Mapping: Non descriptor mode

![](../../Files/Attachments/Pasted%20image%2020260214072328.png)

- In non descriptor mode the entire flash contents are visible in memory its a straight mapping between the flash to memory (More than just BIOS, if any more is present).
- If flash is < 16MB you may see the BIOS mapped repeatedly at high memory until it takes 16MB (picture above)
	- Ofc  it depends on the config, a 4MB BIOS is mapped 4 times in the high 16MB of memory space.
### Descriptor Mode
This mode :
- Enables chipset features like the sharing of the SPI flash chip for other processors like :
	- Integrated gigabit Ethernet, Management Engine and embedded controller
- Provides support for two SPI flash chips
- Divides the SPI flash into regions
- Provides hardware enforced security restricting region access (example : the management engine cant write to the BIOS and vice versa)

Soft Strap Capability :
First what is hard strap, a hard strap is a place in the hardware where a particular pin is pulled up or down to a high or low voltage and that changes the behavior of the hardware. (hard coded by the hardware manufacturer)

Chipset soft strap region are configurable things that provides the ability to use flash NVM as an alternative to hardware pull-up/pull-down resistors for both ICH and PCH (Manufacturer place data in the soft strap region and that chnages the behavior of the hardware). On reset the controller hub reads the soft strap data out of the SPI flash.
##### Memory mapping

![](../../Files/Attachments/Pasted%20image%2020260214073736.png)

- All of the flash chip is mapped to high memory
- and in this mode only the BIOS region of the flash is readable in memory
- all other regions return 0xff on reads not directly visible and accessible like management engine region. only accessible if you went directly to the flash chip but not mapped to memory by default.
### Corruption of descriptor structure

![](../../Files/Attachments/Pasted%20image%2020260214074052.png)

if the data structure at the beginning of the SPI flash chip gets corrupted the system if it supports non descriptor mode will revert to a non descriptor system and return to multi-mapping etc.

This data structure is not supposed to be corrupted unless you get a physical attack.

![](../../Files/Attachments/Pasted%20image%2020260214074421.png)

### Flash access: Direct vs Register

Direct access :
- This applies to memory access (mapped to high memory)
- SPI bus masters (CPU vs ME vs Gbe) are allowed to read only their regions, they cant write via direct access.

Register access :
- Via the MMIO registers 
- Part of the data structure of the flash descriptor that specify different access controls for register access (the BIOS could access the ME to update its firmware as an example)
- Access a region by programming the registers for address to access, type of access, size of access etc.
