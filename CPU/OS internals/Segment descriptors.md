Segment descriptors are the data that the tables have in ram.

- each entry in the GDT and LDT is a data structure called a segment descriptor
- each segment descriptor describes a segment

each segment has a segment descriptor which specifies:
- the size of the segment
- the access rights and privilege level for the segment 
- the segment type
- the location of the first byte of the segment in the linear address space (called base address of the segment)

![Pasted image 20260109064027](../../Files/Attachments/Pasted%20image%2020260109064027.png)
### Long Mode Flag
the `L` bit 21 and describes whether this is a 64bit segment or not (if not its compatibility mode, which exhibits historical 32bit protected mode behavior)
 example:
 if the code segment register which has a segment selector in point to a segment that has the L bit set to 1 that means it operates at a 64 bit mode
![Pasted image 20260109064638](../../Files/Attachments/Pasted%20image%2020260109064638.png)
 this says whether or not the code segment [Segment selectors and registers](Segment%20selectors%20and%20registers.md) L is set to 1 or 0 change between these two modes. 
### Segment Base
 The base address are the most important
 ![Pasted image 20260109065416](../../Files/Attachments/Pasted%20image%2020260109065416.png)

The base address is only 32 bits and only used in compatibility mode, for 64 bits the CS, SS, DS ,ES are always set to 0.

writing to a segment register would cause it to look up some entry in the table and the load he data from the tables using the segment descriptor to the hidden part of the segment register

for FS and GS the hidden part of the segment registers extended to 64 bits is mapped to model specific registers `IA32_FS_BASE` (0xC0000100) and `IA32_GS_BASE` (0xC0000101) MSRs. so full 64 bits can be written here instead of in the segment descriptor.

so software that want full 64bits base address for FS and GS has to do so with these MSRs model specific registers

![Pasted image 20260109070259](../../Files/Attachments/Pasted%20image%2020260109070259.png)

so the values can be fill in by software to create a segment that maps anywhere in the 64 bit address base.

so in FS and GS the memory can also be mapped by the MSRs, so we cannot know if they point to the same things in kernel or user space
### Segment Limit 20 bits
![Pasted image 20260109070745](../../Files/Attachments/Pasted%20image%2020260109070745.png)

used in 32 bit (compatibility mode) specify the size of the segment (in bytes or 4kb blocks) and not actually checked anymore in 64bit mode even for FS and GS
### Granularity Flag
![Pasted image 20260109071007](../../Files/Attachments/Pasted%20image%2020260109071007.png)

says whether the limit is specified in byte or 4096 byte chunks (page size chunks) for compatibility mode, and not used in 64 bit mode
### Present flag
![Pasted image 20260109071203](../../Files/Attachments/Pasted%20image%2020260109071203.png)

0 for not present not valid and should not be interpreted and 1 for present and considered to be pointing to valid segments.
![Pasted image 20260109071340](../../Files/Attachments/Pasted%20image%2020260109071340.png)
### System flag
![Pasted image 20260109071400](../../Files/Attachments/Pasted%20image%2020260109071400.png)
0 for system segment and 1 for data or code segment.
### Type flags
![Pasted image 20260109071520](../../Files/Attachments/Pasted%20image%2020260109071520.png)
4 bit, and depending if its system or non system segment, there is 4 bits that describe 16 different type system and non system segments 

if s = 1
![Pasted image 20260109071835](../../Files/Attachments/Pasted%20image%2020260109071835.png)
#### expand down
because originally the stack grows downward, although read-only && expand down cant be used for stack segments because there will be an error.
#### Conforming segments
this allows lower privilege code to execute them. eg: if you create a conforming code segment and said iam ring 0 segment it will let code of ring 3 execute that ring 0 code. So ring 3 code can jump to ring 0 conforming segment and keep running.
#### Non conforming segments
so if a chunk in memory is described as ring0 segment only ring0 code can execute it, and any ring3 code that try to jump to here will cause an error

the original intel notion of OS services that some shared code might exist in ring2, in a conforming segment, and the OS would want to allow ring3 code to just briefly jump into and do something not particularly security critical

since most operating systems throw all the operating system kernel and services to ring 0 and user mode in ring 3 non confirming is the best choice.
#### execute only
these segment are not writable for security concern and because it is not used

if s = 0
![Pasted image 20260110183800](../../Files/Attachments/Pasted%20image%2020260110183800.png)
system descriptors in IA-32e mode are 16bytes and not 8bytes
### D/B flag
used for different things based on the descriptor type

if the segment descriptor has a Type of code then the D/B flag is called the D field `default opcode size`

this is what actually controls whatever an overloaded opcode is interpreted as dealing with 16 or 32 bit register/memory size, this answers the question about arch1001 how does the computer know if an instruction is 16 or 32 even with the same opcode, it looks based on the code segment that he code as found is the d = 0 its 16 bits and if = 1 then 32 bits. 
![Pasted image 20260110185113](../../Files/Attachments/Pasted%20image%2020260110185113.png)
instructions prefix `66H` can be used to select an operand size other than the default. this overrides the d flag

if the type is a stack segment (data segment) point to by the SS register then the D/B flag is the B flag (big flag) that indicates whether or not the pushes and pops are happening by 16 bits if B = 0 or 32 = 1

if the type is an expend down (not really used) its called the b flag if it 0 the expend down upper bound of 0xFFFF is a maximum 16bit value and if 1 then 0xFFFFFFFF 32 bit value 
### Descriptor Privilege Level  Flag
2 bits in size gives privilege ring of the segment for access controls

if the type of the segment is a non conforming code segment then DPL == 0 so only ring 0 code can execute from within this segment

if the type is a data segment and the DPL == 0 only ring 0 code can read write data from/to this segment.
### Available flag
this has no specific usage if someone wanna use it its here other wise...
## For code segment in 64bit mode
![Pasted image 20260110191337](../../Files/Attachments/Pasted%20image%2020260110191337.png)
the base and limit are graid out cause they are not used
## types of descriptors TSS and LDT
the system segment descriptor for TSS and LDT, in the GDT table there's an entry that points to the LDT and that entry has been expended to 16bytes large so the base address is expended to 64bit value, so it gives a 64bit ADDRESS where in memory you can find the LDT 
![Pasted image 20260110191905](../../Files/Attachments/Pasted%20image%2020260110191905.png)

## Lab

https://youtu.be/2_28USU2qpE
