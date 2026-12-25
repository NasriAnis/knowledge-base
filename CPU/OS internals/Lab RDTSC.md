## U_Guestimate Lab Instructions

1. Put in some custom assembly and see how long that code takes to run.
2. Optionally, change the code to run in a loop multiple times and collect the average, to compensate for debugging and virtualization overhead.

source code : [Source](../../Files/Code/Arch2001/U_Guestimate/Source.c)
assembly : [my](../../Files/Code/Arch2001/U_Guestimate/my.asm)

this Code allows us to use the timestamp counter to time how long it takes to run some code.

there is an assembly file where we can put assembly instructions and see how much time it takes to finish.

the code simply take a timestamp value at the begging and at the end and subtract the two via the compiler intrinsic `__rdtsc()`

On a windows system just use Visual sudio IDE to run this code, In linux do the following:

```
#include <x86intrin.h>  // <--- ADD THIS LINE
#include <stdio.h>

extern void asm_func();

int main() {
    // ... rest of your code
```

Rewrite `my.asm` for NASM since the assembly code in `my.asm` is written using **MASM syntax (Microsoft/Windows)**:
```
section .text           ; "segment .text" or ".code" equivalent in NASM
global asm_func         ; "PUBLIC" equivalent - makes the function visible to C

asm_func:               ; The label marks the start of the function
    mov eax, 0          ; Your original instruction
    ret                 ; Return
                        ; No "ENDP" or "end" needed in NASM
```

Explanation of Changes :

1. **`.code` $\rightarrow$ `section .text`**: In Linux/NASM, executable code goes in the `.text` section.
    
2. **`PROC PUBLIC` $\rightarrow$ `global`**: In NASM, you use `global` to export a symbol so the linker (and your C code) can find it.
    
3. **`asm_func:`**: In NASM, functions are just labels ending with a colon.
    
4. **Removed `ENDP` and `end`**: These are specific to MASM and not used in NASM.

then to assemble:
- **Assemble the ASM file:** You need to turn `my.asm` into an object file. Assuming you have `nasm` installed:
```
nasm -f elf64 my.asm -o my.o
```

- **Compile and Link:** Now compile the C code and link it with the assembly object file:
```
gcc Source.c my.o -o Source
```

- **Run:**
```
./Source
```

output:
```
debian@debian:~/arch2001_x86-64_os_internals_code_for_class/U_Guestimate$ nasm -f elf64 my.asm -o my.o
debian@debian:~/arch2001_x86-64_os_internals_code_for_class/U_Guestimate$ gcc Source.c my.o -o Source
debian@debian:~/arch2001_x86-64_os_internals_code_for_class/U_Guestimate$ ./Source
Start tick count = 0x0000005b9a1c8392
End tick count = 0x0000005b9a1c845a
The profiled code took 0x00000000000000c8 cycles to complete
```

note : when running this in a virtual machine it can tale more than the normal like `0x2408` cycles

---
## U_NavelGaze Lab Instructions

1. Set a breakpoint on `somefunction2()` and run the program and see the output.
2. Remove the breakpoint and run the program and see the output.

source code : [Source](../../Files/Code/Arch2001/U_NavelGaze/Source.c)

Code which looks at itself and changes its behavior if it takes too long to execute (like if a breakpoint is set)

the source code got a bunch of functions that behaves differently when a breakpoint is set and when not this help the malware change it behavior.

same as before add the :
```
#include <x86intrin.h>  // <--- ADD THIS LINE
#include <stdio.h>

extern void asm_func();

int main() {
    // ... rest of your code
```

and then compile the file:
```
debian@debian:~/arch2001_x86-64_os_internals_code_for_class/U_NavelGaze$ gcc Source.c -o Source
```

then run it:
```
debian@debian:~/arch2001_x86-64_os_internals_code_for_class/U_NavelGaze$ ./Source
La de da de da, got yo @$$ haxed didn't ya?
```

this is the output without  any breakpoint.

we can place a breakpoint using GDB on Linux:
```
debian@debian:~/arch2001_x86-64_os_internals_code_for_class/U_NavelGaze$ gdb Source
```

disassemble the main function (optional):
```
pwndbg> disas main
Dump of assembler code for function main:
   0x0000000000001139 <+0>:     push   rbp
   0x000000000000113a <+1>:     mov    rbp,rsp
   0x000000000000113d <+4>:     mov    eax,0x0
   0x0000000000001142 <+9>:     call   0x1187 <someFunction1>
   0x0000000000001147 <+14>:    mov    eax,0x0
   0x000000000000114c <+19>:    call   0x119e <someFunction2>
   0x0000000000001151 <+24>:    mov    eax,0x0
   0x0000000000001156 <+29>:    call   0x11a9 <someFunction3>
   0x000000000000115b <+34>:    mov    rax,QWORD PTR [rip+0x2ece]        # 0x4030 <gDiff>
   0x0000000000001162 <+41>:    cmp    rax,0x7fffff
   0x0000000000001168 <+47>:    ja     0x1176 <main+61>
   0x000000000000116a <+49>:    mov    eax,0x0
   0x000000000000116f <+54>:    call   0x11d8 <someMaliciousFunction>
   0x0000000000001174 <+59>:    jmp    0x1180 <main+71>
   0x0000000000001176 <+61>:    mov    eax,0x0
   0x000000000000117b <+66>:    call   0x11ee <someBenignFunction>
   0x0000000000001180 <+71>:    mov    eax,0x7ac71e55
   0x0000000000001185 <+76>:    pop    rbp
   0x0000000000001186 <+77>:    ret
End of assembler dump.
```

set a breakpoint on the `someFunction2` :
```
pwndbg> b someFunction2
Breakpoint 1 at 0x11a2
```

run the program till the breakpoint then continue:
```
pwndbg> run
Starting program: /home/debian/arch2001_x86-
Breakpoint 1, 0x00005555555551a2 in someFunction2 ()

pwndbg> continue
Continuing.
La de da de de, I'm as innocent as can be!
[Inferior 1 (process 2635) exited with code 0125]
```

The output is not the same.

You can see in the code that the first function sets the `RDTSC` then function 2 just returns something and function 3 does the count and in functions of that count an if statement set the output string.

#lab
