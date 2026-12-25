`IDT[3]` is the breakpoint exception and it is common enough for INT3 to have a separate one byte opcode from (0xCC). INT3 is what debuggers are using when they are setting a "software breakpoint"

![](../../Files/Attachments/Pasted%20image%2020260131051210.png)

when you program a breakpoint on a debugger the debugger changes the first byte of the instruction to 0xCC at the specified address. it keeps its won list of which byte are overwritten to replace them after

---
# Lab U_ProofPudding
this is a program which reads its own memory in order to confirm that when a breakpoint is set, it overwrites a byte with the 0xCC form of the breakpoint interrupt INT3. code at U_ProofPudding [Source](../../Files/Code/Arch2001/U_ProofPudding/Source.c), source code assm code for linux systems :

```
; Created by Xeno Kovah in 2021 for OpenSecurityTraining2 Architecture 2001 class
; This Source Code Form is subject to the terms of the Mozilla Public License, v. 2.0

section .text
global asm_func

asm_func:
   mov rax, bla
bla:
   nop
   ret
```

in our c program it calls this asm function that moves the address of bla to rax then returning the address of bla in the nop instruction then print the address of nop deference it and give us 1 byte of that address. nop = 0x90

when the code executed normally it shows 0x90 that is the return address of nop, but when a breakpoint is set at the nop instruction, so when we break at that address we look at RIP and see whats in this address 0x90 but when we continue it prints 0xCC.
