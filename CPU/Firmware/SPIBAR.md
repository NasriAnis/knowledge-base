 ![](../../Files/Attachments/Pasted%20image%2020260214091342.png)

the intel hardware has a little sub-component inside that provides the interface to the SPI flash chip, this is backed in the PCH or ICH and communicates via the SPI protocol to the external SPI flash chip which can have multiple things in it not just the BIOS.

Chipsec programs this interface to dump a binary of the SPI flash.
### Flash access

![](../../Files/Attachments/Pasted%20image%2020260214091919.png)

There exist some PCI config address space that gonna have some sort of pointer to other registers referring to the SPIBAR MMIO. After that we recognize that there is some ICH or PCH or SOC on the hardware with a SPI hardware sub component and all the accesses to the SPIBAR MMIO registers are mapping to registers inside of the SPI HW.

Intel uses (things) inside of its SPI hardware in order to translates request to the flash chip.

there is two form to access the SPI flash :
#### Hardware sequencing
This just ask for hardware to do the thing and give access.

how that works :
there will be some sort of MMIO and send a command request like saying set the address that i wanna read from to 0x1000 in the SPI flash chip set the type of action to read 4 bytes, that is sent to the SPIBAR MMIO registers that gets translated down into the SPI HW and the elves convert that to a SPI flash command opcode and size.

this command is sent to the SPI flash chip and this is how 4 bytes are read from the SPI flash chip.
#### Software sequencing
This directly tells how to read from the SPI flash chip so it specifies directly the opcode for the SPI flash chip and size and send this to the SPIBAR MMIO through the software sequencing portion of them and this will be handed down exactly as is to the Flash chip.
### Finding SPIBAR
we saw SPIBAR very briefly when talking about RCRBBA [RCBA and RCRB](RCBA%20and%20RCRB.md), RCBA holds RCRBBA which is the base address of the root complex register block.

![](../../Files/Attachments/Pasted%20image%2020260214093818.png)
#### Finding SPIBAR

For ICH 9-10 and PCH 5-9 SPIBAR is located at :
![](../../Files/Attachments/Pasted%20image%2020260214094138.png)

For PCH >= 100 series :
![](../../Files/Attachments/Pasted%20image%2020260214094241.png)

![](../../Files/Attachments/Pasted%20image%2020260214094343.png)

- MEMBAR : which says where in memory the base address register is mapped.

![](../../Files/Attachments/Pasted%20image%2020260214094452.png)
