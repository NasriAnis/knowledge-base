## CR3

![](../../Files/Attachments/Pasted%20image%2020260126075636.png)

- reserved bits are 0
- M is `MAXPHYADDR`, we will pretend it 52 note that every system has its own
- So bits `[51:12]` are the `MSBs` of the Physical address where the `PML4` table can be found
- `PML4` table must be `0x1000`-aligned, so that the bottom 12 bits are 0
- When OSes context switch between different processes, they will change the contents of `CR3` to point at different page hierarchies

for example when CR3 points at a process A :
![](../../Files/Attachments/Pasted%20image%2020260126080636.png)

or process B:
![](../../Files/Attachments/Pasted%20image%2020260126080708.png)

and depending it ill see only the virtual memory depending on a process and ranges defined on the tables.

![](../../Files/Attachments/Pasted%20image%2020260126080828.png)

## PML4E

![](../../Files/Attachments/Pasted%20image%2020260122063533.png)

lets see:
![](../../Files/Attachments/Pasted%20image%2020260126192527.png)

at he right we have the present bit (P) if it is zero then everything is ignored. Accessing a PML4E with a P bit of zero will cause a page fault (#PF, INT 14)

only when the P bit is 1 the other bit above are considered by the MMU

an OS should zero initialize the entire PML4 before filling in select entries for the virtual => physical mapping it wants.

### bit 1
read and write flag :
- if 1 read and writes re allowed
- if 0 only read is allowed

any attempt to write a R/W = 0 yields a (#PF) page fault
### bit 2
user and supervisor flag :
- if 0 only CPL < 3 (supervisor) accesses are allowed
- if 1 any CPL (user & supervisor) allowed

attempts to access a U/S = 0 in CPL = 3 yields a (#PF)
### bit 63
execute disable bit XD initially added for 32 bit system at bit 31, originally called NX no execute in the AMD x86_64 extensions :
- if it is 1 and the MMU is walking through this entry to fetch instructions from memory for execution then (#PF), it cant 

this is the first thing the MMU encounters, the most restrictive thing:
![](../../Files/Attachments/Pasted%20image%2020260126193913.png)

### bit `[M-1:12]`
used to calculate the physical address where the PDPT (Page Directory Pointer Table) can be found by the MMU.

as usual PDPT should be `0x1000` aligned.

## PDPTE

![](../../Files/Attachments/Pasted%20image%2020260127184615.png)

the PDTEs :
![](../../Files/Attachments/Pasted%20image%2020260127184907.png)

### bit 7
bit 7 page size PS indicates whether this entry should be interpreted as pointing at a 1GB page or a page directory.

if it is a 1GB page then bits `[M-1:30]` are the upper bits of the physical address of the page and the bottom 30 bits need to be zero (1GB page alignment)
### bit 8
only available in 1GB page alignment.

the global G bit affects caching of virtual -> physical translations in the translation lookaside buffer TLB when the MMU reads the entry.

if 1, the cached translation is kept when CR3 changes

if 0, the cached translation is flushed when CR3 changes
### bit 6
the dirty bit D bit is often used by OSes to know whether a given memory location has been written to. this can be used in OS strategies for evicting RAM to disk when they run out of free RAM and start page memory to disk.

[https://en.wikipedia.org/wiki/Dirty_bit](https://en.wikipedia.org/wiki/Dirty_bit)

### 1GB pages
![](../../Files/Attachments/Pasted%20image%2020260127185927.png)

this picture from the manual gives us a hint that PS=1 then 30 bits are used to offset to a 2 to a 30 bit size 1GB page

if the PS=0 then the entry is interpreted this way:
![](../../Files/Attachments/Pasted%20image%2020260127190137.png)

all of P. R/W, U/S and XD bits behaves the same as PML4E

when PS=0 then bits `[M-1:12]` are once again the upper bits of 0x1000- aligned physical address where the next table (page directory) can be found, this to find the next table
### note
to take a stab at learning about how the Meltdown mitigation necessitated a design change in Windows, you can read that here: https://msrc-blog.microsoft.com/2018/03/23/kva-shadow-mitigating-meltdown-on-windows/](https://msrc-blog.microsoft.com/2018/03/23/kva-shadow-mitigating-meltdown-on-windows/). Though you’re probably better off waiting until you’ve gotten through the entire paging section. (I’ll probably add PCIDs to this class eventually, but that Meltdown mitigation probably won’t be covered in this class, but instead a future Arch 2011 Windows Internals class…)

## PDE

![](../../Files/Attachments/Pasted%20image%2020260128050708.png)
this is the representation when PS = 0.

![](../../Files/Attachments/Pasted%20image%2020260128051252.png)
when PS = 1 it points to a 2MB page.

![](../../Files/Attachments/Pasted%20image%2020260128050746.png)
### bit 7
Page Size PS indicates whether this entry should be interpreted as pointing at a 2MB page or a page table

if 2MB page, then `[M-1:21]` are the upper bits of the physical address of the page and the bottom 21 bits need to be zero (2MB page aligned)
### P, R/W, U/s, D, G and XD
these bits behave exactly the same as PDTE [Page table entries](Page%20table%20entries.md)
### Address of page table : only when PS = 0
`[M-1:12]` are once again the upper bits of a `0x1000-` aligned physical address where the next table (page table) can be found

## PTE

![](../../Files/Attachments/Pasted%20image%2020260128052220.png)

![](../../Files/Attachments/Pasted%20image%2020260128052238.png)
the only option is 4KB pages no PS bit.
all of the entries we know work the same

bit `[m-1:12]` are the upper bits of the physical address of the page and the bottom 12 bits need to be zero 4KB page aligned.
