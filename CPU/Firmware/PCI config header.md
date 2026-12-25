As we saw about the specification of the PCI address space in [PCI address spaces](PCI%20address%20spaces.md) and [PCI and PCIe](PCI%20and%20PCIe.md) :

- The config space is 256 bytes
- Every PCI device implement this space
- The first 0x40 bytes are a standardized header
- The remaining bytes consist of device specific information per PCI-SIG documentation 

![](../../Files/Attachments/Pasted%20image%2020260211130353.png)

Deeper we find in the first 0x40 bytes (PCI configuration register header):

![](../../Files/Attachments/Pasted%20image%2020260211125614.png)

- Three header types (0-2) in the lower 7 bits of offset 0xE (all of the information depends on the header type) :
	- Type 0 = General device (what we care about)
	- Type 1 = PCI to PCI bridge
	- Type 2 = CardBus Bridge

the first 16 bytes (0-0xF) are the ones that are required (standard and defined the same for all devices) and the rest is optional so the vendor doesn't have to have anything special in the optional part depending on what function the device performs. But if they have they should conform to the outline specification.

PCI device identification :

![](../../Files/Attachments/Pasted%20image%2020260211130544.png)

- The first two fields can be used to identify the device and its basic functionality (sometimes 4 fields are needed)
- Vendor ID (VID) identifies the manufacturer of the device 
	- Allocated by the PCI-SIG to ensure each is unique
	- 0x8086 for intel
- Device ID (DID) identifies the particular device set by the vendor 
- Revision ID is set by the vendor viewed as an extension too Device ID
- Class Code used to identify the generic functionality of the device
- Header Type identifies what type of header to expect
	- Bit 7 being set (0x80) indicates device is a multi-function device (not always)
