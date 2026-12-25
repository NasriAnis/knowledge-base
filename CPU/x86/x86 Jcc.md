If a condition is true, the jump is taken otherwise it proceeds to the next instruction.

### Some Notable Jcc Instructions

- JZ/JE: if ZF == 1
- JNZ/JNE: if ZF == 0
- JLE/JNG: if ZF == 1 or SF != OF
- JGE/JNL: if SF == OF
- JBE/JNA: if CF == 1 OR ZF == 1
- JB: if CF == 1

- Note: Don't get hung up on memorizing which flags are set for what. More often than not, you will be running code in a debugger, not just reading it. In the debugger you can just look at RFLAGS and/or watch whether it takes a jump.

jump if not sign (jns) if SF = 0, jump if sign if SF = 1

## Mnemonic translations

- A = above, underlined unsigned notion
- B = below, unsigned notion
- G = greater than, signed notion
- L = less than, signed notion
- E = Equal (same a Z, zero flag set)
- N = Not (like "Not less than:" JNL)

## Inference...

- There are different conditions for unsigned (above) vs. signed (greater than)...
- Which leads to different assembly instructions for unsigned (JA) vs. signed (JG) comparisons...
- Which implies the compiler emits different code depending on whether the programmer declared variables as unsigned vs. signed...
- Which a reverse engineer / decompiler can use to infer whether variables are likely unsigned or signed

for unsigned `jne`, `jbe`, `jae` where as for signed `jne`, `jle`, `jge` etc
### Some examples
Jump Zero (jz) == Jump Equal (je), which is taken when the Zero Flag is set to 1 after some arithmetic operation yields a result of zero in a register

Jump Not Zero (jnz) == Jump Not Equal (jne), which is taken when the Zero Flag is set to 0 after some arithmetic operation yields a result of non-zero in a register

This level adds in the **unsigned** comparison mnemonics of
- Jump Above (ja) == Jump Not Below or Equal (jnbe)
- Jump Not Above (jna) == Jump Below or Equal (jbe)
- Jump Below (jb) == Jump Not Above or Equal (jnae)
- Jump Not Below (jnb) == Jump Above or Equal (jae)

This level adds in the **signed** comparison mnemonics of
- Jump Greater-than (jg) == Jump Not Less-than or Equal (jnle)
- Jump Not Greater-than (jng) == Jump Less-than or Equal (jle)
- Jump Less-than (jl) == Jump Not Greater-than or Equal (jnge)
- Jump Not Less-than (jnl) == Jump Greater-than or Equal (jge)
