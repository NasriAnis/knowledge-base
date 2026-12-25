![Pasted image 20260108172750](../../Files/Attachments/Pasted%20image%2020260108172750.png)

while the table indicator TI says which of the tables its pointing at, the tables themselves are found using special registers called `GDTR` register and `LDTR` register.

the `LDTR` register behave like a segment register where the limit and base address are hidden and fetched from the `GDT` table, and only a 16 bit area visible.

the table indicator in segment selector stored in register like `cs` `ss` etc or `LDTR`.

the tables are sets of data structures stored in ram.

![Pasted image 20260108193636](../../Files/Attachments/Pasted%20image%2020260108193636.png)

The index 0 in the `GDT` table is not used, when using version of OSes that `LDT` is not used at all the `LDTR` index is set to 0.

## GDTR

![Pasted image 20260108174024](../../Files/Attachments/Pasted%20image%2020260108174024.png)

- The upper 64 bits ("base address") of the register specifies the *linear* address where the GDT is stored 
- The lower 16 bits ("table limit") specify the size of the table *in bytes* (with base+limit specifying the address of the last valid/included byte) 
- Special instructions used to load a value into the register or store the value out to memory 
	- LGDT - Load 10 bytes from memory into GDTR (ring 0)
	- SGDT - Store 10 bytes of GDTR to memory (any ring)

## LDTR

https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1/block-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1+type@sequential+block@bd8cce10061f4acab6b1e658c75c1fe8/block-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1+type@vertical+block@95434d624de84fecbfa8e743c8892ab3

![Pasted image 20260108192412](../../Files/Attachments/Pasted%20image%2020260108192412.png)

- Like the 16-bit segment registers, the 16-bit LDTR has a visible part, the segment selector, and a hidden part, the cached segment info which specifies the size of the LDT
  - The selector's Table Indicator (TI) bit must be set to 0 to specify that it's selecting from the GDT, not from itself ;)
- Special instructions used to load a value into the register or store the value out to memory
  - LLDT - Load 16 bit segment selector into LDTR (ring 0)
  - SLDT - Store 16 bit segment selector of LDTR to memory

what really happens with LDT:
![Pasted image 20260108192537](../../Files/Attachments/Pasted%20image%2020260108192537.png)

Whats the point of LDT

- The original point was to give different processes different views of memory via different segments
  - "In IA-32e mode, a segment descriptor table can contain up to 8192 (2¹³) 8-byte descriptors." (Vol 3, Sect 3.5.2)
- These days, different views of memory for different processes is accomplished by *paging*, and no one uses the LDT for this

https://www.alex-ionescu.com/?p=340
