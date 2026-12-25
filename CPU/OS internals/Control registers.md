There are five control registers which are used to determine the operating mode of the CPU and the characteristics of the current executing task. So, these registers define **how** the processor behaves, not just what data it processes.

| Ctrl register | function                                                                                 |
| ------------- | ---------------------------------------------------------------------------------------- |
| CR0           | System flag that control the operating mode and various states of the processor.         |
| CR1           | Reserved (not used, accessing it raises #UD).                                            |
| CR2           | Memory page fault information.                                                           |
| CR3           | Memory page directory information.                                                       |
| CR4           | Flags that enable processor features and indicate feature capabilities of the processor. |
Control registers can only be read or written through a GP register, in ring 0; there a program can examine the bit flags to determine the operating status of the processor in conjunction with the current running task. This is because CR are critical to system stability changing them can crash the OS and break the memory management.

```
mov eax, cr0     ; Copy CR0 → EAX
# example of moving
```

If a change is required to a control register flag value, the change can be made to the data in the GP register and the register moved to the CR.


These registers control fundamental CPU operating modes and features. Here are the key bits:
![](../../Files/Attachments/20260404203129.png)


![](../../Files/Attachments/20260404203150.png)

## Control registers and paging

In order to understand how page tables works we need to understand the interactions with the control registers.

there are 5 control registers `CR0` - `CR4` which are used for paging control as well as enabling / disabling other features.

![](../../Files/Attachments/Pasted%20image%2020260121095529.png)
dont take in account UMIP / FSBASE / TSD
### CR0
- Protection enabled PE - bit 0 : this must be set to get into protected mode from the default reset state of real mode
- Write protect WP - bit 16 : Stops ring 0 from writing to read only pages if set, used to facilitate "Copy on Write" in OSes trying to optimise how much mem they use by just changing out content of memory on demand when mem is shared between different processes.
- Paging enabled PG - bit 31 : Must be set to enable paging. Requires PE to be set, so we first need to move to protected mode then we can enable paging

![](../../Files/Attachments/Pasted%20image%2020260121100215.png)
### CR4
- Page Size Extensions PSE - bit 4 : allows for pages > 4KB
- Physical Address Extension PAE - bit 5 : allows physical addresses > `2**32`
- Page Global Enable PGE - bit 7 : a feature to make caching page table information more efficient
- 57 bit linear addresses LA47 - bit 12 : a new and even larger memory address space is accessible. new intel extension to extend the usable size of memory space will be seen in future notes.

![](../../Files/Attachments/Pasted%20image%2020260121101211.png)
### So
now we know how to get from REAL TO LONG MODE
![](../../Files/Attachments/Pasted%20image%2020260121100935.png)
we can see now what will takes us into different mode, in log mode CS.L is the cached value of Code Segment CS long bit (cached from GDT)
### CR3

![](../../Files/Attachments/Pasted%20image%2020260121101241.png)

Starts at the base of the page tables, which the MMU walks to translate virtual memory to physical. (this stores a physical address)
### CR2

![](../../Files/Attachments/Pasted%20image%2020260121101356.png)

this one is used when the MMU is trying to walk to the page table but something goes wrong like a permission error or something invalid, CR2 hold the linear address that was trying to be translated by the MMU when the error occurred (page fault error) INT 14 is signaled and its gonna consult the CR2

![](../../Files/Attachments/Pasted%20image%2020260121101709.png)as we can see INT 14
### Accessing control registers 
This is done with the `mov` assembly instructions with ring 0 privilege

`mov CR, r64` and `mov r64, CR`

Different opcodes than normal `mov` and it doesn't support the `r/mX` only registers.
