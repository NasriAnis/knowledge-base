## Immediates

immediate is a constant value that is hardcoded into the assembly instruction.

in RISC-v when an instructions ends with an I like `addi` it means it can take an immediate as an argument

`immN` for N-bit immediate
`uimmN` unsigned N-bit immediate (zero extended not sign extended)
`nzimmN` non zero signed N bit immediate 
`UimmN` upper N bit immediate

imm12 are always shown in decimals in gdb

## Word sizes

RISC-V ISAs define a word as 32bits a half word 16bits and a double word as 64bits

## Reading disassembly

unlike most assembly instructions, stores (like `sd`) are read from left to right.

parenthesis in the disassembly indicate the use of an address as a memory address whether for reading or writing memory.

when instruction addresses go up by 2 bytes instead of 4, there are compressed instructions.

## Pseudo instructions

![Pasted image 20251211145335](../../Files/Attachments/Pasted%20image%2020251211145335.png)

## Bigger picture

![Pasted image 20251221193914](../../Files/Attachments/Pasted%20image%2020251221193914.png)

![Pasted image 20251221193950](../../Files/Attachments/Pasted%20image%2020251221193950.png)
