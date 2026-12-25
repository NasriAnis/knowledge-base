Lets talk about the different locations where SMRAM could be :

- SMBASE can be overwritten only by the SMI handler via rewriting the save state
- Since SMRAM is 32 bit it can only be anywhere in the 4GB physical address range
- SMRAM is relocated at least once (0x30000 on startup)

## SMRAM locations

Intel defines a few locations for SMRAM, These guidelines are provided to make configuration easier for the BIOS developers. Avoid area where SMRAM may overlap with other regions, and to make sure the hardware protection mechanisms can protect it. 

This is all part of building that memory map.

Depending on the ICH or PCH a device has it may differ, on modern PCH there is two option :
![](../../Files/Attachments/Pasted%20image%2020260223063658.png)

We will look at these one by one. As we saw before the Memory Map arrangement :
![](../../Files/Attachments/Pasted%20image%2020260223063819.png)

SMRAM is listed to be at TSEG, and the CSEG is actually at the DOS Compatible Memory Range. 
## Compatible Memory
Looking at DOS in the 4th generation CPU data sheet:
![](../../Files/Attachments/Pasted%20image%2020260223063959.png)

there SMM will live at a fixed area from (A_0000h to B_FFFFh) referring as the legacy video area. If the processor is at SMM it can be used for SMM code but if the processor is not in SMM it will be used as legacy DOS video memory area. This is going to be the compatible CSEG memory range for SMM.

```
Optional :

The address range (F_0000h to F_FFFFh) is the original 8086 reset vector and even on later systems (80286 and later) with 32 bit mode if they would change the code segment they would be restricted by this range.

There is also an Expansion area used for Option ROMs OROMs where traditionally copied to from BIOS and executed
```
#### Enabling Compatible SMRAM
We said it could be video or SMRAM, there is this register with a G_SMRAME :

![](../../Files/Attachments/Pasted%20image%2020260223065514.png)

see lab at [Lab SMI handler in Simics](Lab%20SMI%20handler%20in%20Simics.md)

## Protection

https://www.youtube.com/watch?v=yN217OLdkP0

We said that SMM is used for typical power management and also by BIOS vendors to place some proprietary code into place where it cant be tampered with.

In order to achieve that the BIOS and vendor must take advantage of the hardware restrictions mechanism that intel has build in. 

the first thing is to enable the features using the G_SMRAME flag that we saw previously and then open up the memory range of the SMRAM not the Video memory so it decode ram not VM Then it writes code there and lock it.

![](../../Files/Attachments/Pasted%20image%2020260223071514.png)

If D_OPEN is set to 1, then reads/writes to the 0xA0000-0xBFFFF range will happen to SMRAM

If D_LCK is set to 1, then reads/writes to the 0xA0000-0xBFFFF range will happen to Video Memory

If D_CLS is set to 1, then data reads/writes (not code fetches), even from SMM, to the 0xA0000-0xBFFFF range will happen to Video Memory

Does the BIOS need to set D_OPEN = 0 before setting D_LCK? No
### Attacking SMM

![](../../Files/Attachments/Pasted%20image%2020260223071928.png)
