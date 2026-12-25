![](../../Files/Attachments/Pasted%20image%2020260121124023.png)
So we know that it translates linear address base to physical address base through some sets of tables, as the picture shows the most simple 32 bits 4 kb paging  
### Paging permutations
Different forms of paging can be used by an OS and they are not all mandatory to learn the 32 bit compatibility mode is the main one and other are just extensions  

![](../../Files/Attachments/Pasted%20image%2020260122051848.png)

The physical address width, `MAXPHYADDR` is reported by `CPUID.80000008H:EAX[bit 7:0] `that tells the how much space the processor is capable of accessing 

32 bit systems started with 32-bit linear addresses, extended to access larger physical address spaces, 64 bit systems originally started at 48 bit (not full 64) 

## 4 KB pages

Lets begin with the simplest form
![](../../Files/Attachments/Pasted%20image%2020260122054728.png)

so
![](../../Files/Attachments/Pasted%20image%2020260122055032.png)
till now i have noting to say, for this section we gonna say each entry is 20 bits used to calculate the address of the next table, specifically the upper 20 bits gonna save the next entry and the bottom 12 bit assumed to be 0

![](../../Files/Attachments/Pasted%20image%2020260122055326.png)
the MMU read the upper bits and assume the lower are all 0, and it can use them for other things.

since the 12 bits are assumed to be 0 that mean in order for that table to behave correctly it needs to be placed at an address that ends in 0x000 muliple of 0x1000

this is called being page aligned since a page is 0x1000 4kb

now lets say that these 20 bits point to another table:
![](../../Files/Attachments/Pasted%20image%2020260122060041.png)

if the least significant of the 12 bit page offset is 0:
![](../../Files/Attachments/Pasted%20image%2020260122060122.png)

1
![](../../Files/Attachments/Pasted%20image%2020260122060227.png)

and so forth

if it was ffc and the processor was doing a 4kb fetch
![](../../Files/Attachments/Pasted%20image%2020260122060309.png)

this is the original:
![](../../Files/Attachments/Pasted%20image%2020260122060439.png)

- PDE : page directory entry
- PTE : page table entry

## 4 MB pages

lets move on to:
![](../../Files/Attachments/Pasted%20image%2020260122060651.png)

the only difference is that the `CP4.PSE` is set so if it want the OS can use 4Mb pages at a depth of 1 

this type the most significant upper bits are 10 bits in size not 20
![](../../Files/Attachments/Pasted%20image%2020260122060916.png)

the 10 bits will be used as a physical address for the next 4Mb page 

![](../../Files/Attachments/Pasted%20image%2020260122061104.png)
the 10 bit index + 12 bit page offset will be merged to point at a 4Mb page.

from manual:
![](../../Files/Attachments/Pasted%20image%2020260122061247.png)

in the newest manual:
![](../../Files/Attachments/Pasted%20image%2020260122061353.png)

## PAE

![](../../Files/Attachments/Pasted%20image%2020260122061657.png)
whats the point of this? the PAE ?

because 32 bit systems stated running behind people that could afford more than 4gB of ram and they where limited that the processor couldn't access more than 32 bits of physical ram.

![](../../Files/Attachments/Pasted%20image%2020260122062138.png)
originally the 32 bit linear address page through a page tables an translated to a thing that is within the space of physical ram.

![](../../Files/Attachments/Pasted%20image%2020260122062325.png)
1 to 1 mapping

but now imagine having more ram space than linear address space in the case of PAE than the OS can create a page table that could translate to bigger memory addresses, this way the OS doesn't have to do swap and virtual memory

![](../../Files/Attachments/Pasted%20image%2020260122062757.png)
