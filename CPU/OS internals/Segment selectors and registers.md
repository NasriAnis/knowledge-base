## Segment selectors
As we said logical addresses are far pointers that are composed of a `16bit` segment selector and a 64 bit offset. the segment selector is composed of:
![Pasted image 20260108161853](../../Files/Attachments/Pasted%20image%2020260108161853.png)
A segment selector is a 16 bit data structure, it is used to select a different data structure from one of two tables.
- `GDT` Global Descriptor Table
- `LDT` Local Descriptor Table

the index is indexing into one of the tables, and the tables are tables of data structure that describes segments chunks in memory.
## Segment registers
These are six `16bit` registers that hold a segment selector

| Register | Purpose       | Used in 64-bit mode?   |
| -------- | ------------- | ---------------------- |
| CS       | Code segment  | Yes (mode & privilege) |
| DS       | Data segment  | Mostly ignored         |
| ES       | Extra segment | Mostly ignored         |
| SS       | Stack segment | Mostly ignored         |
| FS       | Special data  | **Yes (base used)**    |
| GS       | Special data  | **Yes (base used)**    |
### Reading and writing Segment Registers
User code can read them and can load DS, ES, FS and GS with selectors the OS allows. CS cannot be loaded with `mov` or `pop`.

using `mov`:
`mov SR, r/m16` and `mov r/m16, SR`

using push and pop onto the stack:
`push sr` , `pop sr`
### Hidden part of segment registers
the hidden part is a cache of information from the lookup tables and not every time from the ram, cant be directly accessed but only the visible to change an entry in a table and then fill in the hidden part

![Pasted image 20260108163927](../../Files/Attachments/Pasted%20image%2020260108163927.png)

from the above segment selector we can do an example:
![Pasted image 20260108164146](../../Files/Attachments/Pasted%20image%2020260108164146.png)
from the `GDT` table when table indicator is set to 0 access information (who is allowed to access this memory at that code segment) is taken from that table to the hidden part

other example:
![Pasted image 20260108164424](../../Files/Attachments/Pasted%20image%2020260108164424.png)
### RPL request privilege level
In `ss` and `cs` the RPL changes between kernel mode and user mode, in kernel mode it points the ring 0 and use mode to ring 3

- Windows maintains different CS, SS segment selectors for userspace processes vs kernel ones
- Windows x86-64 doesn't change DS, ES, FS, or GS *segment selectors* when moving between userspace and kernel (they were the exact same values)
- **The RPL field of the CS and SS segment selectors seems to correlate with the ring for kernel or userspace**

in 32 bits

- Windows 32-bit maintains different CS, SS, & FS segment selectors for userspace processes vs kernel ones
- Windows doesn't change DS or ES when moving between userspace and kernel (they were the exact same values)
- Windows 32-bit doesn't use GS
- **The RPL field of the CS and SS segment selectors seems to correlate with the ring for kernel or userspace**

diff

- FS segment selector changes between userspace and kernel space in 32-bit, whereas it stayed the same on 64-bit
- GS segment selector is completely invalid in 32-bit, whereas it's valid but *seemingly* unchanging between userspace and kernel space in 64-bit
