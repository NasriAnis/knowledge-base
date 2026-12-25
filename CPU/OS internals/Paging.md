As we saw in the [Segmentation](Segmentation.md) diagram:
![](../../Files/Attachments/Pasted%20image%2020260120134036.png)

that logical addresses are transformed to linear addresses through the GDT and we treated linear addresses as physical addresses but now lets talk about virtual addresses.

- logical address : far pointer that specifies a segment selector + offset in that segment
- linear address : flat 32/64 bit notional address space, post segmentation
- virtual address : linear address that takes paging into account
- physical address : offset into physical RAM

as we saw in [Segmentation](Segmentation.md) we did not take into account the paging process.

 ![](../../Files/Attachments/Pasted%20image%2020260120134623.png)

we can see now that virtual addresses are linear addresses analysed through page table structures.
## Terminology
Its called paging because physical memory is divided into fixed size chunks called pages. usually 4 KB.

The analogy is to books in a library. when you need to find some information first you go to the library where you look up the relevant book, then you select the book and look up a specific page, from there you maybe look for a specific sentence or in intel a word.

When paging is enabled a linear address is the same thing as a virtual memory address or virtual memory address so these two can be used interchangeably.

Frame means a page sized chunk of physical memory. so if a page has some particular size the frame refer to that size.

Memory Management Unit MMU is the chunk of hardware in a processor which uses the current execution mode, segmentation information, and paging information (using GDT and LDT) to perform the overall process of translation logical to physical memory addresses.

the Translation Look aside Buffer (TLB) is a cache of virtual -> physical mapping the MMU consults

More information [here](https://en.wikipedia.org/wiki/Memory_management_unit)

![](../../Files/Attachments/Pasted%20image%2020260120140011.png)
when the cpu issue a request for virtual addresses and the MMU translates through the tables to find physical addresses, it can also the TLB as cache if it can get away from the tables
## Virtual memory
#### 1
Paging makes the memory access virtual in a way that no longer does the linear addresses correspond to the exact same physical addresses sent out on the bus lines to RAM (as it does when paging is disabled) but low addresses can map to high addresses or low addresses or no addresses at all.
#### 2
It was always very cost prohibitive to have a `2**32` bytes of ram that is 4gb.
Here is the breakdown:
- **Bytes:** $4,294,967,296 \text{ bytes}$
- **Gibibytes (GiB):** $4 \text{ GiB}$ (since $1 \text{ GiB} = 1024^3 \text{ bytes}$)
- **Gigabytes (GB):** $\approx 4.29 \text{ GB}$ (if using the decimal definition where $1 \text{ GB} = 1000^3 \text{ bytes}$)

and this meant that virtual memory was just translating a large `2**32` byte of space to small chunk of physical memory.

and now when paging is enabled in 64 bits systems, the 64 bit linear address space can and will be mapped to a physical address space less than `2**64` bytes of RAM

2^64 bytes is a massive amount of memory, representing the theoretical maximum address space for a 64-bit system.

In computing terms (binary prefixes), $2^{64}$ bytes is exactly **16 EiB** (Exbibytes).
The Breakdown:
- **Bytes:** $18,446,744,073,709,551,616$ bytes
- **Gibibytes (GiB):** $17,179,869,184$ GiB
- **Tebibytes (TiB):** $16,777,216$ TiB
- **Pebibytes (PiB):** $16,384$ PiB
- **Exbibytes (EiB):** **16 EiB**

so it is necessary that the 64 bit linear address maps to a small physical address, no one has **16 EiB** (Exbibytes) of RAM.
#### 3
it can also be virtual in that a given linear memory address may not actually map to data stored in physical RAM address right now, it can be swapped or paged out to the disk, and swapped paged in on demand when there is an attempt o access it.

definition intel uses in VOL 3, SECT 4.12
#### 4
this lets your OS pretend like it has more RAM than it really does at the cost of a significant performance penalty. (memory hierarchy about speed of ram compared to disk)

but the performance penalty is worth it compared to the alternative of everything breaking and grinding to a halt when all the RAM is in use.

thanks to the paging technology.
