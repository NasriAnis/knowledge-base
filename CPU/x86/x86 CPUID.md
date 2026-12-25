https://en.wikipedia.org/wiki/CPUID

CPU feature identification

this instruction fetch what the chip is running supports like 64bits mode, hardware virtualization, hyper threading, thermal monitors etc

CPUID doesn't take any operands, it takes an input preloaded to eax or possibly ecx. After execution the outputs are stored to eax, ebx, ecx and edx

![Pasted image 20260107152930](../../Files/Attachments/Pasted%20image%2020260107152930.png)

the processor have to be a model late 486s for it to support CPUID, the ID flag bit 21 in the EFLAGS register indicates support for the CPUID instruction and if software can set and clear this flag that means that the CPU executing the procedure supports the CPUID instruction.

documentation : https://www.felixcloutier.com/x86/cpuid
