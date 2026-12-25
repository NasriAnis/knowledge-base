SMRAM goes from SMBASE to SMBASE + SMRAM size.

- SMRAM refers to the entire range where the SMI handler code and data is located

- The start of SMRAM is given by SMBASE, which is a private CPU-internal register
	- Each core has its own SMBASE

- The SMI handler executable code entry points always at SMBASE + 0x8000 (This is also the value the IP "CS:IP" register is set to on entry to SMM)

- Default SMBASE on startup is physical address 0x30000 but can be relocated
	- SMBASE defaults as a base address CS (code segment) in the shadow portion default to 0x30000

- The processors pre-SMI register context is saved into SMRAM on entry and restored on exit  (**Pre-SMI register context** refers to the complete snapshot of the processor's register state _at the moment the SMI fired_ — essentially, everything the CPU was doing before SMM took over.)
	- State Save address starts at SMBASE + 0x8000 + 0x7FFF (+ 0xFFFF)


	- For CPU executing at 32 bit mode at the time of SMI the state-save area is 0x200 bytes

order of how are saved the registers :
![](../../Files/Attachments/Pasted%20image%2020260223060656.png)

we see that SMBASE is also saved and is writable.

- The stored value is always at the same offsets SMBASE + 0xFEF8 even in x86_64 arch

- The only way to change SMBASE (and thus where SMRAM is considered to be) is by changing in the saved value of SMBASE stored in the SMRAM save state area and then doing a RSM the change will occur

	- For CPU that are executing in 64 bit mode at the time f SMI the state save area is 0x400 bytes

for 64 bits intel does save smbase at the same address (32 bit):
![](../../Files/Attachments/Pasted%20image%2020260223061404.png)


- The remaining SMRAM is free to use as SMI handler code and data
- Total size of SMRAM region is defined by the BIOS when it configures SMM

![](../../Files/Attachments/Pasted%20image%2020260223061759.png)

- Each core will have its own SMBASE address offset from the other core(s) SMBASE addresses
    - Like 0x1000 bytes per the above 32-bit example
- Another core could define its SMBASE in a completely separate memory address
    - In this diagram I show them sharing the same SMRAM memory range
    - In practice, some cores may simply execute a dead loop


The BIOS takes and copies code that it would like to have to be the initial SMRAM code physical address at 0x30000 and also create a copy of the actual SMRAM that it wants later somewhere else. Than its going to cause a SMI which would vector to 0x30000 and it enters SMM.

![](../../Files/Attachments/Pasted%20image%2020260223063110.png)

from there it will take the saved area inside SMM and rewrite it to SMBASE = (new SMBASE for the location the BIOS specified)

 Now it can resume and SMBASE is updated.

see lab at [Lab SMI handler in Simics](Lab%20SMI%20handler%20in%20Simics.md)
