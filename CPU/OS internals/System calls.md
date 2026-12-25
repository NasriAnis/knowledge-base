When having security control like rings, the kernel need to be the bridge between the hardware and fully control resources and restrict access from lower privilege code user space to higher privilege code.

we have already seen 2 mechanism which can achieve this like Call Gates and interrupts, but those are currently not the preferred methods in x86-64 syscall are.

```
syscall and sysenter
```
these instruction are used to jump from lower to higher privilege.

## Evolution of computing system
in the first systems like DOS where the OS and applications where all mixed in one memory space with no separation, the application may call through the OS to have access to some hardware but the problem here is hat the app can sort of go around he OS

So ones rings 0 and ring 3 separation come into place, ring 0 takes control and wants to restrict things from user space ring 3, like the hardware user space is not allowed to talk to the hardware directly it has to go through the kernel and that is what enforce privileges like on files, on actions etc.

the kernels acts like a bridge where it filter what is going o the hardware and what returning from it, the kernel may abstract things to provide a more meaningful interface between the kernel and user space to guarantee a stable api between the two that is called the system call interface
## System call interface
that is a set of function the kernel exposes to user space for the user space to use them and call into the kernel it does the work and transfers back.

there is going to be a central dispatcher where all the sys calls the kernel provide will call into from a central dispatcher from user space to a CD in the kernel space.

![Pasted image 20260118053109](../../Files/Attachments/Pasted%20image%2020260118053109.png)

## Option to bridge between kernel and user space (arrow between the CDs)
we saw the first one call gate (windows 95), then comes interrupts INT 0x2E (windows XP - 7, windows 10) INT 0x80 (linux, BSDs, macOS), different OS can use different interrupt if they want to.

the last mechanism are system calls from intel Pentium 2 there was a `sysenter` to transition between user space to kernel space and `sysexit` to return back to user space, these where adapted in 32 bit systems like windows XP, linux 2.5+

for 64 bit we saw AMD extended the architecture and added `syscall` and `sysret` used by 64-bit Windows and Linux

![Pasted image 20260118054017](../../Files/Attachments/Pasted%20image%2020260118054017.png)
from this graph we see that compared to interrupt gate and call gate `syscall` and `sysenter` are the fastest that is why OSes prefers to use them.

## 32-bit vs 64-bit support

|              | SYSENTER/SYSEXIT<br>    (intel invented) | SYSCALL/SYSRET<br>  (AMD-invented) |
| ------------ | ---------------------------------------- | ---------------------------------- |
| AMD 32 bit   | yes                                      | yes                                |
| intel 32 bit | yes                                      | no                                 |
| AMD 64 bit   | no                                       | yes                                |
| intel 64 bit | yes                                      | yes                                |

So for 32 bit it is preferred to use SYSENTER/SYSEXIT and for 64 bit SYSCALL/SYSRET 

To an operating system what it can use in the given hardware should it fall back to interrupts or new syscall and sysret etc 

for this the OS has to look for MSRs and MSR says to look at CPUID 

![Pasted image 20260118055126](../../Files/Attachments/Pasted%20image%2020260118055126.png)
in bit 0 of extended feature enable that s `syscall`, if set to 1 it enables `syscalls` instructions in 64 bit long mode 

![Pasted image 20260118055206](../../Files/Attachments/Pasted%20image%2020260118055206.png)
the `syscall` is dependent upon bit 11 `syscall` capabilities of the processor for only 64 bit

## Conclusion

System calls are always used to make the transition between user to kernel space for performance reasons but they are always the most compromised.
