when an interrupt occurs and return the stack is solicited, to understand how the stack behave in the save state we need to understand he Tasks
## Tasks
is a hardware mechanism that support multitasking by saving and restoring state like registers, but tasks wasn't getting used for that purpose just like segmentation a lot of things where removed with the x86-64 extensions

only one element is still in use TSS
## Task State Segment TSS
this is a must for OSes by virtue of being consulted on stack switching (privilege changing interrupts)
#### Task register TR
that looks very similar to the LDTR 
![Pasted image 20260115192334](../../Files/Attachments/Pasted%20image%2020260115192334.png)

to set this register 
- LTR load 16 bit segment selector to TR (need privilege 0)
- STR store 16 bit segment selector of TR to memory

![Pasted image 20260115193222](../../Files/Attachments/Pasted%20image%2020260115193222.png)

![Pasted image 20260115193244](../../Files/Attachments/Pasted%20image%2020260115193244.png)
no more task gate in 64 bit

![Pasted image 20260115193350](../../Files/Attachments/Pasted%20image%2020260115193350.png)

how he TSS descriptor look like (similar to LDT)
![Pasted image 20260115193501](../../Files/Attachments/Pasted%20image%2020260115193501.png)

![Pasted image 20260115193539](../../Files/Attachments/Pasted%20image%2020260115193539.png)

how the TSS look like in 64 bit system
![Pasted image 20260115194019](../../Files/Attachments/Pasted%20image%2020260115194019.png)

64 bit value at the bottom called RSP0 and when an interrupts occur and changing state to ring 0 this is whats gonna be used as the RSP to decide where to throw things to the stack, so the RSP0 needs to be set up by the kernel in some kernel space locations (so it is not modifiable) there where the sate will be saved.

if the processor was changing to ring 1 the RSP1 will be used instead similarly to change to ring 2 RSP2 will be used

there is also a new elements for x86-64 IST interrupt stack table that are a list of different value used for different interrupts in the descriptor table IDT (every one can use a different stack) for more precision

for the old 32 and 16bit
is saved states in general purpose registers Segment registers and SSR etc
## so
TSS helps the hardware know where to push states in the stack by providing stack pointers.

## Lab: examine a 64-bit TSS

1. Run `!ms_gdt` and pick any TSS64 entry address
2. Run `dt -b nt!_KTSS64 <TSS address>` to interpret the memory at that address as a Microsoft `_KTSS64` structure type
3. Take a look at which of the RSP# ring level stack locations are filled in. Take a look at which of the Interrupt Stack Table (IST) entries are filled in.
4. If your VM has more than 1 processor, go dump a different TSS64 entry from a different processor from the `!ms_gdt` output. Are the values in that entry different from the first entry?
