what really happens when someone attempts to enter a linear address and when the MMU is walking page tables and it encounters a page with a present bit set to 0.

it invokes a page fault (#PF) (IDT[14]), the page fault handler (whatever the OS put into IDT entry 14) then determines whatever it can recover from the fault.

![](../../Files/Attachments/Pasted%20image%2020260129074510.png)

When a page fault occurs the address that the MMU was attempting to translate to a physical address automatically put into the CR2 register.

![](../../Files/Attachments/Pasted%20image%2020260129074635.png)

the page fault is one of the types of error that pushes an error code that will be handled by the page fault handler.

![](../../Files/Attachments/Pasted%20image%2020260129074753.png)

Here is the format of a page fault error:
![](../../Files/Attachments/Pasted%20image%2020260129074836.png)

from that there is two primary reason for page faults:
- non present pages / invalid mappings of linear to physical addresses
- permission issues
### Cases of recoverable page faults
- page is paged out (swapped) to disk, the organisation of the swap is OS specific
- automatic stack growth
- attempts to write read only memory, if memory is intended t be copy-on-write
### Cases of unrecoverable page faults
- no valid linear-to-physical translation
- attempts to write in read only memory that is not intended to be copy-on-write
- user code accessing memory marked as supervisor
- SMAP/SMEP/XD permission violations.

## Swap encryption and debugging tricks

### Swap file encryption
is sensitive data like crypto keys exists in RAM and that RAM is paged out to disk that potentially exposes the data to attackers who have full disk access, either through intra OS permissions or extra OS physical access

Most OSes address this through encrypting the RAM as its page out , and decrypting it ass it paged in.
### Research / Debugging trickery
there is only 4 possible read/write hardware breakpoints

if you have too many locations to monitor in memory, some debuggers / instrumentation engines may support using page faults as a way to halt the system every time that target memory is read from or written to.
