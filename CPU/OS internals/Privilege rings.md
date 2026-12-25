One of the most fundamentals security mechanisms that exists on modern OSs.

![Pasted image 20260107181616](../../Files/Attachments/Pasted%20image%2020260107181616.png)

![Pasted image 20260107181631](../../Files/Attachments/Pasted%20image%2020260107181631.png)

![Pasted image 20260107181712](../../Files/Attachments/Pasted%20image%2020260107181712.png)

![Pasted image 20260107181741](../../Files/Attachments/Pasted%20image%2020260107181741.png)

## DPL, CPL and RPL

https://gemini.google.com/share/7805584c4e34
https://www.youtube.com/watch?v=Z-NbSCBJ_Rs

- **DPL:** The privilege required by the memory (0 for Kernel).
- **CPL:** The current power of the CPU (0 when in the Kernel).
- **RPL:** The privilege of the person who provided the pointer (3).

## Current privilege level (CPL)

protection rings are the interactions between RPL requested privilege level inside of the segment selector, DPL descriptor privilege level inside of the segment descriptor and the CPL current privilege level

- "the CPL is defined as the protection level of the current executing mode"
- "the CPL field is (bit 0 and 1) of the CS segment register"

![Pasted image 20260111134257](../../Files/Attachments/Pasted%20image%2020260111134257.png)
### Privilege Enforcement 
Privilege rings are automatically enforced by the hardware on instruction fetches (like code execution) and data fetches

example:
if attempting a control flow transition via `JMP / JCC / CALL / RET` from on e segment into a different segment the hardware will check the DPL of the target segment and allow the access only if the privilege is right: `CPL == DPL` for a non-conforming code segment, `CPL <= DPL` for data

see VOL 3 section 5.9 "Privileged instructions " for all instructions that can only execute at CPL == 0 suck as `LGDT / LLDT`

it is not possible to modify the CPL part in the segment selector, the MOV cant load the CS register this will result to an invalid opcode exception, also there is no POP for the CS as the other SS etc... so how do we set the CS to become ring 0 ??? look at [Call gates](Call%20gates.md)

## Conclusion

### 1
it is the kernel responsibility for setting up `user space` before transitioning from ting 0  to ring 3 in the first place and making sure that it allows `user space` programs to run, in such a way that the CS register with the segment selector RPL == 3 which point to a segment descriptor with DPL == 3 

in that way since the CS register that has an RPL of 3 also mean that the CPL also has a value of 3 when code is executing in the context of that code segment

this way the kernel has created code that running in ring 3 `user space`
### 2
like wise its the kernel responsibility that when it sets up its own kernel space when exiting down to user space and making sure that when control returns to the kernel they transition to a CS register with the segment selector RPL == 0 which point to a segment descriptor with a DPL == 0. in that way CPL == 0

that way the code is running in ring 0 `kernelspace`
### RTFM
Vol 3 sect 5.5
