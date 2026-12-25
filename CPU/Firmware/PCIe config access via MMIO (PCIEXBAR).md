This is the extended :

![](../../Files/Attachments/Pasted%20image%2020260212054717.png)

up to 4KB. [PCI address spaces](PCI%20address%20spaces.md) , [PCI and PCIe](PCI%20and%20PCIe.md).

As we said the only way to access the extended config space is by MMIO and not PIO.

The BIOS needs to set the register PCIEXBAR to the location that it wants the memory controller to start routing to PCI space (the location where something should be mapped to memory).

from an old 3 series data sheet :
![](../../Files/Attachments/Pasted%20image%2020260212055217.png)

that means: (The one in red is the picture seen above)
![](../../Files/Attachments/Pasted%20image%2020260212055636.png)

there is some big long arrays of 4KB of PCIe address spaces when laid down end to end starting at PCIEXBAR can end up up to 256MB of MMIO.
## MMIO access 
looking at indexing in MMIO will look different than PIO that we saw in [PCI config access via port IO](PCI%20config%20access%20via%20port%20IO.md), we saw that there is only 8 bits for the offset we can access only 0x100 bytes at a time (256 bytes) that why PIO cannot get us access to the full extended PCIe config address space.

in the other hand the encoding for accessing via MMIO:

![](../../Files/Attachments/Pasted%20image%2020260212060807.png)

has 12 bits offset usable that means access to 0x1000 bytes (4KB) full offset and also we see (35-28) PCIEXBAR can be mapped above 4GB depending on the CPU :
![](../../Files/Attachments/Pasted%20image%2020260212061042.png)
## PCIEXBAR
at BDFO 0:0:0,0x60 except 1st gen core with its SAD_PCIEXBAR, BDF 0:0:0 is the DRAM controller (it is responsible for setting this big chunk of MMIO).
#### What PCIEXBAR does:
PCIEXBAR (PCI Express Extended Base Address Register) is a register that defines the **base physical address** where PCIe configuration space is mapped in system memory for MMIO (Memory-Mapped I/O) access.

**Its role in PCIe configuration access:**
1. **Sets the starting address**: PCIEXBAR contains the base address where the PCIe configuration space begins in physical memory (e.g., it might be set to `0x90000000` or similar)
2. **Enables MMIO access**: Once configured, you can access PCIe configuration space by reading/writing to memory addresses instead of using traditional I/O port instructions (PIO)
3. **Address calculation**: To access a specific device's configuration space via MMIO:

```
   Physical Address = PCIEXBAR + (Bus << 20) + (Device << 15) + (Function << 12) + Offset
```

**In the context of your question:**
When you see an address like `0x9135aba70`:
- The upper bits come from PCIEXBAR (the base address it was configured with)
- Bits [19:15] encode the device number (0x15)
- Bits [14:12] encode the function number
- Lower bits encode the register offset

**Why it's important:**
- PCIEXBAR must be found/configured first before you can use MMIO to access PCIe config space
- It allows access to the extended 4KB config space (vs. only 256 bytes with legacy PIO)
- Different systems may configure PCIEXBAR at different base addresses
