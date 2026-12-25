As we saw in the previous lab there was a `swapgs` instruction at the entry point of a `syscall` [Lab syscall MSRs](Lab%20syscall%20MSRs.md)

the manual says "when using `syscall` to implement system calls, there is no kernel stack at the OS entry point. Neither is there a straightforward method to obtain a kernel pointer to kernel structures from which the kernel stack pointer could be read. Thus, the kernel cannot save general purpose registers or reference memory" (from `swapgs` description)
### swapgs - Swap GS Base Register
kernel only instruction.

- Exchange the GS base linear address (mapped to `IA32_GS_BASE`) which is the hidden portion of he segment register of GS at is mapped o this `MSR` with the one found in he `IA32_KERNEL_GS_BASE` `MSR` (`0xC0000102`)
- It is useful for interrupts handlers a well as `SYSCALL` handlers to swap them back and forth what is effectively your user-space base address pointing at a specific data structure and kernel base address.
- `swapgs` is called in the way in and out

More info about GS base [here](https://gemini.google.com/share/936bb3e4b36b)

![Pasted image 20260119075857](../../Files/Attachments/Pasted%20image%2020260119075857.png)
### Reminder from FS and GS

![Pasted image 20260119080048](../../Files/Attachments/Pasted%20image%2020260119080048.png)

![Pasted image 20260119080122](../../Files/Attachments/Pasted%20image%2020260119080122.png)
### What are these Data structures

![Pasted image 20260119080332](../../Files/Attachments/Pasted%20image%2020260119080332.png)

[1] Microsoft says “Thread Information Block (TIB)” but that’s really just the first field of the TEB[3]  
[2] [https://en.wikipedia.org/wiki/Win32_Thread_Information_Block](https://en.wikipedia.org/wiki/Win32_Thread_Information_Block)  
[3] [https://www.geoffchappell.com/studies/windows/km/ntoskrnl/inc/api/pebteb/teb/index.htm](https://www.geoffchappell.com/studies/windows/km/ntoskrnl/inc/api/pebteb/teb/index.htm)  
[4] [https://www.kernel.org/doc/html/latest/x86/x86_64/fsgs.html](https://www.kernel.org/doc/html/latest/x86/x86_64/fsgs.html)  
[5] [https://akkadia.org/drepper/tls.pdf](https://akkadia.org/drepper/tls.pdf)  
[6] [https://www.geoffchappell.com/studies/windows/km/ntoskrnl/inc/ntos/amd64_x/kpcr.htm](https://www.geoffchappell.com/studies/windows/km/ntoskrnl/inc/ntos/amd64_x/kpcr.htm)  
[7] [https://www.geoffchappell.com/studies/windows/km/ntoskrnl/inc/ntos/i386_x/kpcr.htm](https://www.geoffchappell.com/studies/windows/km/ntoskrnl/inc/ntos/i386_x/kpcr.htm)  
[8] [https://programmersought.com/article/66147379106/](https://programmersought.com/article/66147379106/)
### Base
if CPUID.07H.0H:EBX.FSGBASE[bit 0] = 1 && CR4.FSGSBASE = 1 it means that the processor supports the instructions (all user space):
- RDFSBASE
- RDGSBASE
- WRFSBASE
- WRGSBASE

which can be used instead of RDMSR / WRMSR (ring 0 only) to read / write the FS and GS BASE addresses 

CR4 bit 16 has to be set to 1 so the asm instru works :
![Pasted image 20260119081157](../../Files/Attachments/Pasted%20image%2020260119081157.png)


“A possible end to the FSGSBASE saga": [https://lwn.net/Articles/821723/](https://lwn.net/Articles/821723/)
