![](../../Files/Attachments/Pasted%20image%2020260216132852.png)

here is a map of whats inside the Flash chip, both the BIOS region and the Flash descriptor have the same place across multiple vendors (BIOS because that is where the reset vector is and the descriptor because the system expects to read from this region for it) and the Flash descriptor points to every base of every region (it lays out the description of how the other information are stored on the flash chip).

The regions can differ depending on the Chipset system.

flash descriptor data structure :
![](../../Files/Attachments/Pasted%20image%2020260216133112.png)

BIOS in intel systems Firmware interface table :
![](../../Files/Attachments/Pasted%20image%2020260216133454.png)

There a pointer for that data structure at 4GB - 40h.

BIOS on modern UEFI systems :
![](../../Files/Attachments/Pasted%20image%2020260216133639.png)

This have some sort of file system.

![](../../Files/Attachments/Pasted%20image%2020260216133710.png)

On non UEFI systems like coreboot :
![](../../Files/Attachments/Pasted%20image%2020260216133739.png)

CSME Region :
![](../../Files/Attachments/Pasted%20image%2020260216133835.png)

Intel Gb Ethernet region :
![](../../Files/Attachments/Pasted%20image%2020260216133906.png)

Documentation exist.

For the rest no documentation.
