## `SYSCALL` - system call
when a `syscall` is called :
- save RIP of address after `syscall` into `RCX`, to return
- change the RIP for kernel space into a value stored in the `IA32_LSTAR` `MSR` (`0xC0000082`),  `MSR` gonna be written by ring 0 so no danger there
- save `RFLAGS` into `R11` register
- clears each bit in `RFLAGS` that has its bit set in `IA32_FMASK` `MSR` (`0xC0000084`), (`RFLAGS` &= ~`IA32_FMASK`) ~ means inverted
- load CS with value stored in `IA32_STAR` `MSR` (`0xC0000081`) bits `[47:32]` and SS = (CS + 8)

we normally expect that RIP and CS would combine with `RSP` and SS to say where is my new code and stack, it actually define SS but not define how `RSP` is saved so its up to user space side before it gets in the kernel or kernel side after it gets into the kernel to save the `RSP` and get sure it restored.
## `SYSRET` - system return
it do the inverse of the `syscall`
- restore RIP from `RCX` (kernel responsibility if it uses `RCX` it needs to return it)
- restore `RFLAGS` from `R11`
- loads `CS` with value stored in `IA32_STAR` `MSR` bits `[63:48]` and adds 16 (incremented it up to move the index within the `GDT`)
- loads SS with value stored in `IA32_STAR` `MSR` bits `[63:48]` and adds 8 (SS below CS)
- whichever side of kernel / user saved the `RSP` is responsible for restoring it

## Visualizing the MSRs

![Pasted image 20260118062550](../../Files/Attachments/Pasted%20image%2020260118062550.png)

visualization and example : https://www.youtube.com/watch?v=3bbg2QY8LbE
### what about `syscall` arguments
it is not defined in `x86` so its up to each OS 
