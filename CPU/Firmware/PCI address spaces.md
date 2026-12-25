PCI implements three address spaces :

1. PCI configuration space (up to 256 bytes)
	- Required : define the specifications, every PCI device has a configuration space

2. PCI MMIO space
	- Optional : dependent on whether the device manufacturer needs to map system memory to the PCI device

3. PCI PIO space
	- Optional : Same as PCI memory space

As we saw before the physical RAM can be used to access peripherals as we say in [Memory-mapped IO (MMIO)](Memory-mapped%20IO%20%28MMIO%29.md).

With the configuration address space there will be some numbers of BUS:DEVICE:FUNCTIONS worth of configuration address space (as we saw in [PCI and PCIe](PCI%20and%20PCIe.md) we have a number of buses devices and functions available for indexing in the PCI architecture)

for example 0:0:0 that mean BUS 0 DEVICE 0 FUNCTION 0 will have 256 bytes of PCI configuration address space accessible via MMIO or PIO and this is one of the devices accessible 256 bytes at a time.

we could get as many as devices we have stacked in physical memory if MMIO or even PIO space.

Now we introduce device drivers for a network interface card NIC, this driver is essential because he will talk to the NIC to configure it receive and send packet from it so the driver needs a way to talk to the NIC via PCI.

The driver sends a block of code to the CPU via instruction decoder bla bla bla until it arrives to the NIC internal registers :

![](../../Files/Attachments/Pasted%20image%2020260209173511.png)

when tweaking these registers it sets up another chunk of physical memory, bytes to be determined by the NIC MMIO space (this is the second address space that is available + the one required for configuration)

also optionally the internal access to the registers could have also mapped a to be determined number of bytes pf NIC in the PIO space.

these are the three address space that a PCI device could have.

The device driver now interface with the two new optional address spaces (MMIO or PIO or even the config space) to access the NIC to feed packets configure it etc 
