## Push
the push instruction automatically decrements the stack pointer RSP by 8 in 64bit and 4 in 32bits

![Pasted image 20251111051415](../../Files/Attachments/Pasted%20image%2020251111051415.png)
## pop
the pop instruction automatically increment the stack pointer by 8 or 4 

![Pasted image 20251111051436](../../Files/Attachments/Pasted%20image%2020251111051436.png)

## Stack slots

A 64-bit CPU uses **64-bit registers** → **8 bytes per register**. Memory is naturally aligned in **8-byte slots** for pointers, saved registers, local variables, return addresses, etc.
So each stack entry (one “line” in your diagram) is:
`8 bytes  =  0x8`

That’s why the offset increases or decreases by **0x8** each time.
