In arch 2001 we saw how logical address translates to physical addresses through linear and virtual address spaces (if paging is enabled)

the pages role is to translate a linear address to a physical address [Paging](../OS%20internals/Paging.md)

We saw that a 32 bit linear address space `0xFFFF0000` passed through page tables and translated to a physical address at this address, well that was a lie.

As we saw before this memory is mapped to the SPI flash chips so it goes through page tables and instead of accessing RAM it does Memory Mapped IO to access SPI flash chips but it could also access other IO devices like network cards, graphic cards.
## Two Types of IO
1. Port IO (PIO)
	- Also called port-mapped IO (PMIO) or isolated IO
	- was covered in arch 2001
2. Memory mapped IO (MMIO)

- Both methods map peripheral devices other than CPU and RAM 
- Address space of each is accessed using assembly instructions
	- Typically restricted for ring 0 privileges
	- Real mode has no implementation of rings since it just boot up so no privilege escalation needed
## Memory Map

Boot Process Memory Mapping:

* On startup the processor is only aware of one memory range
	-  Often called the Boot Block, it contains the entry vector and uncompressed BIOS code
* The hardware automatically maps the top 512 KB of physical address space to the last 512KB of SPI flash memory lower addresses than this can also be accessed look at [BIOS decode registers](BIOS%20decode%20registers.md) 
	- Non-negotiable, does not matter if your system has < 4 GB of RAM, the system never actually accesses that as RAM. Rather, it is mapped to the flash device.
* The rest of system memory needs to be configured by the BIOS code!

![](../../Files/Attachments/Pasted%20image%2020260207052204.png)

The BIOS job is to configure all of this :
![](../../Files/Attachments/Pasted%20image%2020260207052541.png)

to :
![](../../Files/Attachments/Pasted%20image%2020260207052609.png)

The BIOS fill in this memory and understand whats mapped where, and make thing don't overlap.

In order to not loose the memory mapped IO region intel has a solution for that. So there is registers that points to a base and limit it remaps the chunk of ram to a specified address stolen by the MMIO in the physical address space.

this is used to overlap with system management mode in order to break past some access control 

![](../../Files/Attachments/Pasted%20image%2020260207053242.png)

Physical memory remapping reclaim mechanism diagram, from talk about using it to attack, which you’ll see much more about once you get to the SMM section on remapping attacks later in the class: [https://invisiblethingslab.com/resources/bh09usa/Ring%20-3%20Rootkits.pdf](https://invisiblethingslab.com/resources/bh09usa/Ring%20-3%20Rootkits.pdf)

## What memory mapped means

When the memory controller be going to RAM it sees that should instead be destined for some particular peripheral and hands it to it via whatever peripheral access mechanism exists in the system then the peripheral decides where it goes from there.

### Example not MMIO
we have the instructions :
```
mov rax, 0xF007
mov bl, byte ptr [rax]
```

it is fetching from an address into bl :
![](../../Files/Attachments/Pasted%20image%2020260207054344.png)

So the address will go to registers then an instruction decoder tells that there is a memory access to the the memory controller who has a giant lookup table of things mapped to memory ranges 

![](../../Files/Attachments/Pasted%20image%2020260207054607.png)
And more...

And this is the BIOS job to set up all of these configurations (internal registers of CPU and memory controller).

if it isn't an MMIO case then the memory controller will send to request to DRAM. And get back from memory and set it to bl.
### Example PCIe device MMIO
Lets consider now an address that corresponds to a PCIe device so its a memory mapped IO:
```
mov rax, 0xf812f007
mov bl, byte ptr [rax]
```

![](../../Files/Attachments/Pasted%20image%2020260207055138.png)

So the memory controller passes it to the PCIe hardware then to the DMI down to the PCH thats gonna send it to the PCIe network card so that hardware says to what the address offset correspond of memory or registers etc and sends it back.
### Example SPI device MMIO

![](../../Files/Attachments/Pasted%20image%2020260207055609.png)

Memory controller -> PCIe hardware -> PCH ->  SPI hardware -> SPI flash chip -> registers or non volatile voltage storage etc
### CPU perspective
the CPU sees like these addresses come from memory and accesses from there these peripherals.

![](../../Files/Attachments/Pasted%20image%2020260207055848.png)
