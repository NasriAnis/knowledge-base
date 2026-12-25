We will return to this peace of code of the OPTIPLEX BIOS we saw in [PCI config access via port IO](PCI%20config%20access%20via%20port%20IO.md):
```
mov dx, 0xCF8
mov eax, 0x8000F8F0
out dx, eax
mov dl, 0xFC
mov eax, 0xFED1C001
out dx, eax
```

when parsing `0x8000F8F0` we found 0:31:0,0xF0

to figure what this is we need to read the PCH datasheet, Bus 0 is reserved for personal use of intel so Bus 0 Device 31 then we will search in the table for  function 0

This can differ but for me this is the enhanced SPI interface. If you has a device in front of you it is possible to look at the device ID to identify it.

we will talk about the OPTIPLEX when looking at the ID we find that its a 7 series data sheet, when looking at the data sheet we find our device :

![](../../Files/Attachments/Pasted%20image%2020260212045303.png)

there we see a bunch of PCI configuration address space specified, this is a bunch of 256 byte of PCIe Config address space to tell how intel choose to place information's. 

![](../../Files/Attachments/Pasted%20image%2020260212045515.png)

We can find the LPC BIOS decode enable that we talked about earlier, that map physical memory to the FLASH access.

We also see the BIOS control register, for now we will continue learning about RCBA Root Complex Base Address and explain what was happening in the first few assembly instructions and why the DELL BIOS was accessing the offset F0h-F3h we saw.
## RCBA
looking at the offset in the data sheet :

![](../../Files/Attachments/Pasted%20image%2020260212050701.png)

The value `0xFED1C001` was written into this offset as we saw in the assembly instructions earlier, the least significant 1 represent the enable bit and the the upper bits are the Base Address or Root Complex Register Block Base Address RCRBBA `0xFED1C000`.
### what is a Root complex
A root complex is a PCIe thing that mediates access to memory for the CPU but also PCIe devices :

![](../../Files/Attachments/Pasted%20image%2020260212051202.png)

this gives a look at how DMA (Direct Memory Access) works, as we know certain PCIe peripherals could access Memory without having to pass through the CPU, So MM devices could be directly accessed and redirected from Memory to a certain device.

For example a NIC card the CPU could be placing packets in Memory and the NIC card access them in order to send them and write a buffer of new incoming packet in Memory without the need of the CPU.
### Back then it used to be in the GMCH
When the architecture was north and south bridge :

![](../../Files/Attachments/Pasted%20image%2020260212051941.png)

back the memory control hub had access to the memory and the CPU didn't, it makes sense that i will be root complexes inside the MCH (2 RCRBs) one for DMI and for memory.
### RCRB MMIO
What exactly is the RCRB and why setting this particular value ? 

So we has Device 31 function 0 offset F0 this offset is the RCBA which holds RCRBBA and DELL was writing a value of `0xFED1C000`, this is a Base address of RCRB and its some chunk of MMIO and DELL wrote the address to say that they want this MMIO range to be at base address `0xFED1C000`.


![](../../Files/Attachments/Pasted%20image%2020260212052642.png)

Inside the RCRB is a bunch or register :
![](../../Files/Attachments/Pasted%20image%2020260212052939.png)

As we will be searching for the SPI flash access control mechanisms and inside this RCRB for older machines we find at an offset of `0x3800` there will be some MMIO registers that have to do with R/W the flash chip.

## Lab: look up the RCRBBA

This is simple we just have to look at the address on the LPC datasheet and find the right entry for RCRBBA.

i found this in the VOl2 of my PCH data sheet :

![](../../Files/Attachments/Pasted%20image%2020260212053647.png)

i don't have the correct offset because i use a newer version.

if i had it i would search for address :
Bus 0 Device 31 Function 0 and offset 0xF0.
