- Each assembly instruction gets encoded into bytes that specifies this instruction and its parameters.

![](../../Files/Attachments/Pasted%20image%2020260929072927.png)

For example looking at these Y86-64 instructions (the simplified x86-64 used in the book):
- the first byte is split into two identifiers
	- the high order part (code) : related instruction get the same high order part
	- the low order part (function) : specify an instruction between related instruction
![](../../Files/Attachments/Pasted%20image%2020260929073705.png)

- registers specifiers 4 bits
	- each register has a specific id that is specified in the rX slots
	- registers id range from 0x0 to 0xE, 0xF for no registers
![](../../Files/Attachments/Pasted%20image%2020260929073723.png)

- An 8 bytes constant word
	- Immediate value
	- Address

---

Both x86-64 and Y86-64 use little endian meaning that the bytes are encoded in reverse order.

for example the instruction: `rmmovq %rsp, 0x123456789abcd(%rdx)` is encoded like this : `4042cdab896745230100`.
