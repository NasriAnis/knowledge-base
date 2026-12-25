To understand how the intel privilege ring work we have to understand segmentation.

Segmentation provides a mechanism for dividing the processors addressable memory space (called linear address space) into smaller protected address spaces called segments.

| **Feature**      | **Why does it exist?**                                                                                                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Segmentation** | **For Organization & Privilege.** It tells the CPU: "This block is Code (don't allow writing)" and "This block is Data (don't allow executing)."                                                                |
| **Paging**       | **For Efficiency.** It allows the OS to pretend every program has 4GB of RAM, even if you only have 2GB. It maps small 4KB "pages" wherever they fit in RAM, avoiding "fragmentation" (wasted holes in memory). |
##### Some graphs
![Pasted image 20260107182256](../../Files/Attachments/Pasted%20image%2020260107182256.png)

less complicated version
![Pasted image 20260107182328](../../Files/Attachments/Pasted%20image%2020260107182328.png)

but in reality it is like this :
![](../../Files/Attachments/Pasted%20image%2020260304092815.png)


| **Register** | **Purpose**                                                                                                     |
| ------------ | --------------------------------------------------------------------------------------------------------------- |
| **CS**       | **Code Segment**: Where the executable instructions live.                                                       |
| **DS**       | **Data Segment**: Where global variables and data live.  string-to-string operations                            |
| **SS**       | **Stack Segment**: Where local variables and function calls live.                                               |
| **ES/FS/GS** | **Extra Segments**: Used for additional data handling (FS/GS are often used by Linux for thread-local storage). |

## Segment addressing
fundamental and required in intel hardware.

- "There is no mode bit to disable segmentation."
- "To locate a byte in a particular segment, a **logical address** (also called a far pointer) must be provided. A logical address consists of a segment selector and an offset."
- "The physical address space is defined as the range of addresses that the processor can generate on its address bus"
- Linear address space is a flat 64 bit space

![Pasted image 20260107182814](../../Files/Attachments/Pasted%20image%2020260107182814.png)
logical address (far pointer) = 16 bit segment selector + 32/64 bit offset
### 1. The Three Main Address Types
In modern Intel systems (Protected Mode), an address goes through two "transformation machines" to become a real location in RAM.
#### **A. Logical Address (The "Segment:Offset" Pair)**
This is what your program actually "sees" and uses in its instructions. It consists of two parts:
- **Segment Selector:** A 16-bit identifier (like a "Box Number").
- **Offset:** A 32-bit (or 64-bit) number representing the exact byte inside that box.

> **Far Pointer:** A "Far Pointer" is simply a variable that stores both parts of a Logical Address (the Segment and the Offset). A "Near Pointer" only stores the offset.

#### **B. Linear Address (The "Virtual" Address)**
Once the CPU takes that Logical Address and does some math (adding the segment's base address to the offset), you get a **Linear Address**.
- In modern Linux (like your **Ubuntu host**), the "Segment Base" is almost always **0**.
- This means your **Logical Address Offset = Linear Address**. This is why people often use the terms "Virtual Address" and "Linear Address" interchangeably.
#### **C. Physical Address (The "Real" RAM)**
This is the final result. It is the actual electrical signal sent to your RAM sticks to fetch data.

**The Page Table** tells the CPU: "The data for Linear Address `0x1234` is actually located in Physical RAM at `0x5678`."
### How are addresses types translated
segmentation translates logical addresses to linear addresses automatically in hardware by using table lockups, but software fills in the tables

![Pasted image 20260107182842](../../Files/Attachments/Pasted%20image%2020260107182842.png)

![Pasted image 20260108164954](../../Files/Attachments/Pasted%20image%2020260108164954.png)
### What is paging
when the processor first starts up there is no support for paging (If Segmentation divides memory into **variable-sized** chunks (segments can be any size), **Paging** divides memory into **fixed-sized** chunks (usually **4 KB**).) so the virtual address doesn't exists. so linear == physical addresses

more info about it in [Paging](Paging.md) 
##### Some graphs
![Pasted image 20260107184002](../../Files/Attachments/Pasted%20image%2020260107184002.png)

![Pasted image 20260107184022](../../Files/Attachments/Pasted%20image%2020260107184022.png)

## What says the Manual
![Pasted image 20260108135156](../../Files/Attachments/Pasted%20image%2020260108135156.png)

in most OSes it is used like this:
![Pasted image 20260108135329](../../Files/Attachments/Pasted%20image%2020260108135329.png)

## Implicit and explicit use

segmentation can either be use explicitly or implicitly, the most common ways to use it explicitly.
### Implicit usage
the most common method of specifying a segment selector is to load it in a segment register and then allow the processor to select the register implicitly, depending on the type of operation being performed. the processor automatically chooses a segment according to the rules given.

![Pasted image 20260114053133](../../Files/Attachments/Pasted%20image%2020260114053133.png)

the processor will automatically explicitly choosing the register used based on what type of access its doing from example code the processor will use the CS segment etc

you can also remark something called string instructions, what are they:
![Pasted image 20260114053443](../../Files/Attachments/Pasted%20image%2020260114053443.png)

these are just moving from data segments DS to the extra segment ES, in 64 bit its not the case anymore
### Explicit usage
assembly which explicitly specifies which segment register it wants to use, just prefix the memory address with a segment register and a colon

near pointer `mov rax, [rbx]` we can also have a move from a logical address far pointer `mov rax, fs:[rbx]`

windows 32 uses a lot the fs register in 64 bit it is the gs that is the most used.

the assembly just puts a prefix on the instruction to say (when this instruction is asking for memory, its actually asking for memory in this segment)

## Conclusion

### Segmention
Still used for things like backward compatibility but in x86-64 its mostly disabled
but still important for understanding interrupts (select From gst ldt) or system calls (fs gs registers in msr)

also when reversing windows or linux there is fs and gs segments being used to reference data structures

AMD let gs and fs so OSes could use them to put data structure at those segment as 32bit
### Misc instructions
- `mov sr, r/m16` and `mov r/m16, sr`
- `push/pop sr`
- `sgdt/lgdt` store and load GDTR
- `sldt/lldt` store and load LDTR
