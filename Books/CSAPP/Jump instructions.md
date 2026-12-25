![](../../Files/Attachments/Pasted%20image%2020260726100832.png)

Direct jumps are specified with a label as an operand, indirect jump in the other hand has am operand address written `*[operand]` this can be a register `*%rax` that uses the value inside the register to jump into or reads the jump target from a memory location `*(%rax)`

## Encoding

There are several encoding for jump instruction the most used ones are:
- PC relatives: encode the difference between the address of the target instruction and the address of the instruction immediately following the jump.
- Absolute address: using 4 bytes to directly specify the target

This is the original program:
![](../../Files/Attachments/Pasted%20image%2020260726103528.png)

This is the `.o` format of the program:
![](../../Files/Attachments/Pasted%20image%2020260726103154.png)

we can see in the first jump instruction encoding (second byte) `0x3` that when we add to the next instruction address `0x5` we get the place where the jump wanna redirect the flow `0x8`.

Similarly, the target of the second jump instruction is encoded as 0xf8 (deci- mal −8) using a single-byte two’s-complement representation. Adding this to 0xd (decimal 13), the address of the instruction on line 6, we get 0x5, the address of the instruction on line 3.

After linking the program we get this:
![](../../Files/Attachments/Pasted%20image%2020260726103437.png)
