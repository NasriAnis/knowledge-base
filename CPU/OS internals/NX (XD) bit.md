Originally the NX (no execute) bit was an AMD x86 extension. Intel picked it up as well, calling it instead eXecute Disable XD bit. its more commonly referred to NX

intended to help FW / OS / VMM software build exploit mitigation by marking areas such as the stack and heap as non executable.

the bit helps implement a "W^X" write XOR execute policy whereby memory can either be writable or executable but not both
- before x86_64, segmentation could make every non-code segment non executable, but no one used segmentation for this
- projects such as PaX for linux started providing (W^X) permissions before hardware support was available on x86 but at a significant perf cost.

Any pages which have a PTE, PDE, PDPTE with the XD = 1 are non executable, XD bit encountered earliest in page table is the first thing the MMU read.

![](../../Files/Attachments/Pasted%20image%2020260130055051.png)

Attempts to execute from there cause a page fault.

Microsoft refers to the utilization of XD as data execution prevention DEP or hardware DEP. Software DEP refers to Microsoft structured exception handler sanity checking safeSEH and has nothing to do with XD.

to check if the CPU supports NX:
![](../../Files/Attachments/Pasted%20image%2020260130055357.png)![](../../Files/Attachments/Pasted%20image%2020260130055423.png)
