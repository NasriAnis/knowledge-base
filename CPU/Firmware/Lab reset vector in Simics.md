# Windows Instructions

1. cd C:\Users\user\simics-projects\my-simics-project-1
2. simics.bat targets\qsp-x86\firststeps.simics

# Linux Instructions

1. cd ~/simics-projects/my-simics-project-1
2. ./simics targets/qsp-x86/firststeps.simics

# Common Instructions:

1. Enable reverse execution in the GUI, so that you can back up if something happens which you don’t understand.
2. Open up disassembly, registers, and memory windows. For the memory window, you want to make sure it’s set to “board.mb.phys_mem”, since it defaults to virtual memory, but there’s no paging and thus no virtual memory at the reset vector.
3. Step through the code, trying to understand all the control register writes, and segmentation setup.
4. You can stop stepping through once you get to a loop that’s walking backwards 0x1000 bytes at a time, looking for a magic constant 0x8C8Ce578. That is the code looking for a [UEFI firmware filesystem](https://github.com/tianocore/edk2/blob/master/UefiCpuPkg/ResetVector/Vtf0/Ia32/SearchForBfvBase.asm).
---
After setting up everything we begin to dissect the instructions by stepping into it.
#### 1
After some instruction we find the Clear the Interrupt flag CLI instruction :
![](../../Files/Attachments/Pasted%20image%2020260203132147.png)

this prevent interrupt to occur when loading so it doesn't get stopped.

#### 2
![](../../Files/Attachments/Pasted%20image%2020260203132253.png)

we have a move from BX to DS segment register:
![](../../Files/Attachments/Pasted%20image%2020260203132410.png)

then we will have a move of value to BX then a load GDT with CS:[BX] :
- BX = 0xff98
- CS = ![](../../Files/Attachments/Pasted%20image%2020260203132740.png)

In this specific instruction `lgdt cs:[bx]`, the **Base** used to find the GDT descriptor is the **hidden base of the CS (Code Segment)** register.

we know that :

| **Part**       | **Visible?**    | **Where it comes from** | **Why it exists**                                                      |
| -------------- | --------------- | ----------------------- | ---------------------------------------------------------------------- |
| **Selector**   | Yes             | Set by the Programmer   | To give the OS a way to switch memory contexts.                        |
| **Base/Limit** | **No (Hidden)** | Loaded by CPU Hardware  | To make memory translation **instant** without repeated table lookups. |

and :

| **Term**     | **What it is** | **Role in Memory Access**                                                                                                                                                                   |
| ------------ | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Selector** | `0xf000`       | This is the "ID card." In **Real Mode**, it’s a simple multiplier. In **Protected Mode**, it’s an index that points to an entry in a table (the GDT or LDT) to load the rest of the values. |
| **Base**     | `0xffff0000`   | The starting physical/linear address of the segment. Any offset in your code is added to this base to find the actual location in memory.                                                   |
| **Limit**    | `0x0000ffff`   | The "fence." it defines the size of the segment. If you try to access an offset larger than this limit, the CPU triggers a General Protection Fault.                                        |
| **Attr**     | `0x0093`       | The "permissions." This bitmask tells the CPU if the segment is Read/Write, Execute-only, its Privilege Level (Ring 0 vs Ring 3), and if it's currently "active."                           |
| **Valid**    | `1`            | A simple boolean. `1` means the descriptor cache is loaded and the CPU can safely use this segment.                                                                                         |
So in our case its going to be the Base address + whats inside of BX the offset this gives : 0xffffff98

the GDTR will be loaded up with 6 bytes :
![](../../Files/Attachments/Pasted%20image%2020260203133843.png)

at the address where lgdt is pointing. the bottom 2 byte gonna be the GDT limit and the next 4 byte are going to be the GDT base

as we can see it is loading to the GDTR:
![](../../Files/Attachments/Pasted%20image%2020260203134159.png)

more info in [GDT and LDT](../OS%20internals/GDT%20and%20LDT.md) and [Segment selectors and registers](../OS%20internals/Segment%20selectors%20and%20registers.md) and the site https://www.felixcloutier.com/x86/lgdt:lidt where it is explained.
#### 3
After that we find that we mov to CR0 some values :
![](../../Files/Attachments/Pasted%20image%2020260203134258.png)

we can see that :
![](../../Files/Attachments/Pasted%20image%2020260203134325.png)

PE the protected mode enabled is set so it is transitioning from real mode to protected mode you can see the graph in [Firmware overview](Firmware%20overview.md) . [Control registers](../OS%20internals/Control%20registers.md) 
#### 4
now we have a long jump through the GDT :
![](../../Files/Attachments/Pasted%20image%2020260203134828.png)

this is segmentation the 0x10 is a segment selector [Segment selectors and registers](../OS%20internals/Segment%20selectors%20and%20registers.md) that is 0b10000. The index is the upper 13 bits (0x10 >> 3 = 2), so it selects entry 2 of the GDT.

we can take the GDTR base address and search for it on the memory dump :
![](../../Files/Attachments/Pasted%20image%2020260203135419.png)
 every 8 bytes will be a GDT entry, the first one is all zero and that is normal as it is invalid.

in the instructions we saw that the addresses are all in the form of ffxx but because of the code segment selector base ffff0000 its actually in higher ranges.
#### 5
after this jump we do transition to the address :
![](../../Files/Attachments/Pasted%20image%2020260203140103.png)

![](../../Files/Attachments/Pasted%20image%2020260203140114.png)
#### 6
then we see an :
![](../../Files/Attachments/Pasted%20image%2020260203140145.png)

this get set up all of these data segments to point at the first index of the GDT.

bin(0x8) = 0b1000, we see that its the first entry.

![](../../Files/Attachments/Pasted%20image%2020260203140354.png)

it also fill in everything base limit etc of the hidden part from the GDT.
# SO
we can see that the system tries to get out of the real mode as fast as possible set some control bits set up the gdt and move into 32 bit protected mode.

#lab
