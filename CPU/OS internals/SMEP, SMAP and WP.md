All of R/W, U/S, XD are access control mechanisms limiting what user or kernel code can do

back to CR0 we saw the WP bit 
![](../../Files/Attachments/Pasted%20image%2020260127183057.png)

Write protect WP bit 16 stops ring 0 from writing to Read only pages, used to facilitate copy on write in OSes

this WP decides if the kernel can write if it isn't set it can do whatever it want even in R/W not set

the WP also plays a role in SMAP/SMEP logic
![](../../Files/Attachments/Pasted%20image%2020260127183410.png)

![](../../Files/Attachments/Pasted%20image%2020260127183420.png)

why it stops the kernel? A common technique in kernel exploitation is to prepare data in user space, which is easier for the attacker to control, and then make the kernel read or execute that user space content.Access prevention prevents the kernel from reading and Execution prevention prevent it from executing code in user space.

# Exercise
- is CR0 set in your VM
- are smep or smap set in you CR4

So after a brief look at my VM i got these values:
```
cr0            0x80010033          [ PG WP NE ET MP PE ]
cr2            0x0                 0
cr3            0x7eb6a000          [ PDBR=519018 PCID=0 ]
cr4            0x660               [ OSXMMEXCPT OSFXSR MCE PAE ]
cr8            0x0                 0
efer           0xd00               [ NXE LMA LME ]
```

for the process look at the previous Lab [Lab PML4E](Lab%20PML4E.md)

Hex CR0 0x80010033 => 0b10000000000000010000000000110011
we will take a look at the 16 bit : 1, yes WP in CR0 is set

hex CR4 0x660  => 0b11001100000
we will take a look at bit 20 and 21 : they are not set
