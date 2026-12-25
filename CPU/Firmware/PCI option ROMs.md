A PCI/PCIe option ROM is x86 executable code located in the flash chip on a PCI device that the BIOS loads and runs (can be a security issue) , this can have multiple architectures native code on it so the device can load in multiple architectures PPC/ARM/SPARC/x86.

Not every device will have one, this depends on whether that type of device has a standard that it follows or not and thus the BIOS has a standard driver which can work with many pieces of hardware.

example : GPUs, NIC, Hardware RAID controller.

![](../../Files/Attachments/Pasted%20image%2020260213072809.png)
We can see that is has a high privilege level.

![](../../Files/Attachments/Pasted%20image%2020260213072855.png)
There is what a SPI flash chip look like, non volatile storage chip. Can be anywhere and found in the Mother board. This chip has the BIOS code.

- Runs by the CPU/BIOS during boot process typically with ring 0.
- Behave the same on PCI and PCIe
- They are configured via a separate BAR called the Expansion ROM Base Address Register
- called both Options ROMs and Expansion ROMs in different PCI documentations.

 In the PCI standardize header :
 ![](../../Files/Attachments/Pasted%20image%2020260213073401.png)

- On general type PCI devices its located at offset 30h
- On bridge devices its at 38h
- BIOS initialize the OROM BAR like the other BARs but hands off execution control to the code it points to
- OROMs are copied to memory before being executed, on legacy system they are copied to the 0xC0000 to 0xDFFFF range

Expansion ROM base address register :
![](../../Files/Attachments/Pasted%20image%2020260213073727.png)

- The LSB determines whether accesses to the Expansion ROM are permitted. When asserted to 1, they are permitted
- Even when a device has an Expansion ROM, its BAR may still be 0 (meaning access to it is not permitted)
- Like the normal PCI BARs, the OROM BAR is R/W

![](../../Files/Attachments/Pasted%20image%2020260213073929.png)

the Option ROM is enabled if the LSB of the expansion ROM register is set to 1 and the second bit of Command is set to 1

As normal BARs the BIOS will write all 1s in the Register then reads back see [PCI BARs](PCI%20BARs.md).

- The return address indicates both the size of the ROM and the memory alignment (mask) required by the ROM:
- Per the above example:
- Size = ~0xFFFE0000 +1 = 0x20000 bytes
- ROM must be mapped to a 128KB-aligned memory address
    - So addresses like XXX00000, XXX20000, XXX40000, etc


![](../../Files/Attachments/Pasted%20image%2020260213074332.png)

This because the BIOS is responsible for maintaining the Memory map so it has to keep track of whats where all the time over the system.

After the Base address is set up the BIOS accesses the SPI via MMIO and copies it to the RAM via `memcopy()` and once there is a copy in RAM the BIOS calls it directly in order to execute the code (that an attacker could have installed in this device).

![](../../Files/Attachments/Pasted%20image%2020260213074817.png)

Before jumping into it the BIOS does a sanity check of data structures expected to be at the beginning :
![](../../Files/Attachments/Pasted%20image%2020260213074934.png)

the 0th byte have to be 55 the 1st AA and if that is not the case it will not jump to it (this is not a normal Option ROM), if it is at offset 3 there is an entry point that says where specifically in this memory mapped region it should in order to execute the code.

Think of Option ROM as drivers that need to execute in the context of the BIOS in order to communicate the the device even if the BIOS doesn't have a driver for it.

It contains code because when the BIOS is confronted with a lot of PCI peripherals it may not have a driver built in into it and it is expected to grab a driver off of the device and execute it that will initialize all the rest of the registers in that particular hardware and make it available for running and being used.

UEFI security system are there to prevent malicious code to execute using digital signatures of the option ROMs that attacker can modify unless they can forge a digital signature.

## History of attacks

https://www.youtube.com/watch?v=zRCDPKS06U4

## Lab

### Size Up the OROM BAR & MMIO Read From It

Because OROMs are only meant to be used by the firmware at boot time, you’re less likely to break anything by fiddling with them from within the context of the OS.

**_Note:_** You might not have any OROMs on your system. It depends on how many add-ons you have plugged in. I.e. how many PCIe/thunderbolt peripherals, and whether they are standardized types or non-standardized.

### Instructions

0. Use either RWE or Chipsec.
1. Pick a device with a non-zero OROM BAR value. Create a copy of that value.
2. Write all 0xFs to that BAR.
3. Read back the value, and convert it to a size.
4. Write the original value back to the OROM BAR.
5. Use your tool to read physical memory at the address. Check if it starts with 0xAA55. If so it’s probably valid OROM content.
