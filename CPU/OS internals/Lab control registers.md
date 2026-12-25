## Lab Instructions

1. Examine the state of your control registers, either by:
    - Scrolling down in the Registers window until you find them.
    - Entering commands like `dx @cr0,b` to display the register contents in binary.
2. Answer the below questions.

## Lab Questions

1. Which of the CR0.{PG, WP, PE} bits we just learned about are set in your VM?
2. Which of the CR4.{LA57, PGE, PAE, PSE} bits we just learned about are set in your VM?
---
- Examine the state of your control registers by using gdb:

So we will use the same setup as the previous labs Since i don't have a windows system. [Lab syscall MSRs](Lab%20syscall%20MSRs.md) [Lab IDT tables](Lab%20IDT%20tables.md) etc

i assume that everything is set up from previous labs.

```
qemu-system-x86_64   -kernel /usr/lib/debug/boot/vmlinux-6.12.63+deb13-amd64  -initrd /boot/initrd.img-6.12.63+deb13-amd64   -append "console=ttyS0 nokaslr"   -nographic   -s -S
```

then in another terminal:
```
# Start GDB with your debug symbols
gdb /usr/lib/debug/boot/vmlinux-6.12.63+deb13-amd64

gdb /usr/lib/debug/lib/modules/6.12.63+deb13-amd64/vmlinux

# Inside GDB, connect to the frozen QEMU instance
(gdb) target remote :1234

# run the program
(gdb) c

# after some time 
(gdb) ctrl+C
```

then:
```
pwndbg> info registers
rax            0x13fdf10f2a        85864812330
rbx            0x83a5              33701
rcx            0x79c200            7979520
rdx            0x112466            1123430
rsi            0x0                 0
rdi            0x13fddfeac4        85863688900
rbp            0xffffc90000013dd8  0xffffc90000013dd8
rsp            0xffffc90000013d60  0xffffc90000013d60
r8             0x1e3239            1978937
r9             0x0                 0
r10            0xffffffff82c64540  -2100935360
r11            0x2                 2
r12            0x1                 1
r13            0x846d              33901
r14            0x47                71
r15            0x0                 0
rip            0xffffffff81c9bc57  0xffffffff81c9bc57 <delay_tsc+55>
eflags         0x203               [ IOPL=0 IF CF ]
cs             0x10                16
ss             0x18                24
ds             0x0                 0
es             0x0                 0
fs             0x0                 0
gs             0x0                 0
fs_base        0x0                 0
gs_base        0xffff888004600000  -131391566118912
k_gs_base      0x0                 0
cr0            0x80050033          [ PG AM WP NE ET MP PE ]
cr2            0xffff888003c01000  -131391576600576
cr3            0x2c22000           [ PDBR=11298 PCID=0 ]
cr4            0x6f0               [ OSXMMEXCPT OSFXSR PGE MCE PAE PSE ]
cr8            0x1                 1
efer           0xd01               [ NXE LMA LME SCE ]
```

we can see:
```
cr0            0x80050033          [ PG AM WP NE ET MP PE ]
cr2            0xffff888003c01000  -131391576600576
cr3            0x2c22000           [ PDBR=11298 PCID=0 ]
cr4            0x6f0               [ OSXMMEXCPT OSFXSR PGE MCE PAE PSE ]
cr8            0x1                 1
```
---
- Which of the CR0.{PG, WP, PE} bits we just learned about are set in your VM?

look at CR0:
```
cr0            0x80050033          [ PG AM WP NE ET MP PE ]
```

translate the hex value into binary:
```
0x80050033 => 0b10000000000001010000000000110011
```

as we know from [Control registers](Control%20registers.md)
- PG bit 31 : set to 1
- WP bit 16 : set to 1
- PE bit 0 : set to 1
---
- Which of the CR4.{LA57, PGE, PAE, PSE} bits we just learned about are set in your VM?

look at CR4:
```
cr4            0x6f0               [ OSXMMEXCPT OSFXSR PGE MCE PAE PSE ]
```

translate the hex value into binary:
```
0x6f0 => 0b11011110000
```

as we know from [Control registers](Control%20registers.md)
- LA57 bit 12 : set to 0
- PGE bit 7 : set to 1
- PAE bit 5 : set to 1
- PSE bit 4 set to 1

#lab
