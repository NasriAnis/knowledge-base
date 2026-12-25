lets see how the segmentation work in 16 bit real mode :

- 16-bit operating mode
- it allows 20-bit segmented memory access 1MB 
- When operating in real-address mode ion 16 bit real mode, the default addressing and operand size is 16 bits
    - Recall we said in Arch2001 that even in long mode (native 64-bit mode) the default address and operand size were only 32 bits, and they required an instruction override to extend to 64 bits
- An address-size override can be used in real-address mode to enable access to 32-bit addressing (like the extended general-purpose registers EAX, EDX, etc)

![](../../Files/Attachments/Pasted%20image%2020260204060241.png)

- the segment selector is stored in one of the CS, DS, SS, ES, GS
- 16 bit segments selector contains a pointer to a memory segment
- 16 bit effective address can access up to 64KB (2^16 bytes) of memory address within given segment.
- Segment selectors combines with effective address to provide a 20 bit linear address.

In practice since its a 16 bit effective address within the given segment we are only accessing memory 64KB at a time so the selector has to be shifted around to access 64 KB at a time in a 1MB region.

Since in 16 bit segmentation work like just adding two value opposite of 32 and 64 bit where its more complex, it leads to duplication of linear addresses for different segment selectors and effective address.
