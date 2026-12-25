Refresher [Port IO vs MMIO](Port%20IO%20vs%20MMIO.md)

When it comes to addressing a particular area of the PCI configuration address space we use a term called BDFO that stands for BUS, Device, Function, Offset also written as B:D:F.O or B/D/F,O or B:D.F,O

![](../../Files/Attachments/Pasted%20image%2020260209182009.png)
## Compatible space access
There is two way to access the compatible PCI configuration space registers 0 to 255 PIO or MMIO but the only way to access the PCIe extended configuration space 256 to 4KB is by MMIO

Since the BIOS needs PIO to configure and use after the MMIO we will begin with PIO.
## Compatible PCI configuration space
Compatible PCI config space access is configured using port IO address / data pair see [Port IO ranges and styles](Port%20IO%20ranges%20and%20styles.md), Specifically two 32 bit IO addresses are used to generate configuration transactions (these two aren't listed in the fixed IO AS registers in the datasheets) :
- 0xCF8 (Config addr) : This is a **write-only** 32-bit register. You use it to tell the PCI controller exactly which device and which register you want to access.
- 0xCFC (Config data) : Once you have written the target address to `0xCF8`, the "bridge" is open. Now, you use **0xCFC** to actually move the data.

these two ports are the classic gateway to the **PCI Configuration Space** :

video (in GitHub this cant be shown):

![](../../Files/Attachments/2026-02-09%2018-35-33.mkv)

IO port Config Data - 0xCFC : 
- 32 bits of data to send or receive

IO port Config Address - 0xCF8 :

![](../../Files/Attachments/Pasted%20image%2020260209183953.png)

- **32 bits decoded as above. Tricky!**    
- **Bit 31**: When set, means all reads and writes to **CONFIG_DATA** are PCI Configuration transactions
- **Bits 30:24**: Read-only and must return 0 when read
- **Bits 23:16**: Select a specific Bus in the system (up to 256 buses)
- **Bits 15:11**: Specify a Device on the given Bus (up to 32 devices)
- **Bits 10:8**: Specify the function of a device (up to 8 devices)
- **Bits 7:0**: Select a 4-byte-aligned offset within the Configuration Space (access to up to 256 bytes)

Now lets see whats going on here : 
![](../../Files/Attachments/Pasted%20image%2020260209184345.png)

video (in GitHub this cant be shown):

![](../../Files/Attachments/2026-02-09%2018-45-06.mkv)
## Whats PCIe device 0:31:0

![](../../Files/Attachments/Pasted%20image%2020260209184927.png)

# Blog
Programmed I/O accesses: a threat to Virtual Machine Monitors? by Loïc Duflot & Laurent Absil : [PacSec 2007 Slides](https://web.archive.org/web/20160408094501/http://www.ssi.gouv.fr/archive/fr/sciences/fichiers/lti/pacsec2007-duflot-papier.pdf)

“Programmed IO” is being used as a term that can mean “variable-range port IO” or “configurable memory-mapped IO”. Note the mentions of ports 0xCF8/CFC in the slides. We will return to this paper one more time after covering the SMM section.
