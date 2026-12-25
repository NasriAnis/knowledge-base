[Lab link](https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1/block-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1+type@sequential+block@1db2a69a33454692bc051a8f511a9b8f/block-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1+type@vertical+block@d52b860db9e5450696de4688e6796ef9)
## Lab Instructions

1. Use the WinDbg `rdmsr` command to look at the values in the various MSRs mentioned in the slides (you’ll need the slides to answer the below questions anyway.)

## Lab Questions

1. What is the name of the function where SYSCALL lands you in the kernel?
2. What is the first assembly instruction?
3. What is the ring 0 CS segment selector?
4. What is the ring 0 SS segment selector?
5. What is the ring 3 CS segment selector?
6. What is the ring 3 SS segment selector?
7. Which segments previously seen in the GDT have now been shown to be used here, and which haven’t?
8. What is MSR 0xC0000083 probably used for based on it’s value?
9. What are the specific bits from RFLAGS which are masked out on SYSCALL?

---
# Setup
Since we will use a `debian` server and `gdb` the instructions will be a little different as we did in he [Lab IDT tables](Lab%20IDT%20tables.md)

first we need o install tools to inspect MSRs:
```
sudo apt update
sudo apt install msr-tools
sudo modprobe msr
```

now we can directly red MSRs using their address:
```
# Read LSTAR
sudo rdmsr -x 0xc0000082

# Read EFER
sudo rdmsr -x 0xc0000080
```
-x gives the output in hex.

| **Register** | **Address**  | **Why you need it**                                               |
| ------------ | ------------ | ----------------------------------------------------------------- |
| **LSTAR**    | `0xc0000082` | The address execution jumps to when you type a command (syscall). |
| **STAR**     | `0xc0000081` | Defines the CS/SS segment selectors for the switch.               |
| **SFMASK**   | `0xc0000084` | Which flags (like Interrupts) are cleared during the syscall.     |
| **EFER**     | `0xc0000080` | Check bit 10 (LMA). If it's `1`, you are in 64-bit mode.          |
now we can look whats inside various MSRs:

| MSR   | **Address**  | value inside         |
| ----- | ------------ | -------------------- |
| LSTAR | `0xc0000082` | `0xffffffff9f200080` |
| STAR | `0xc0000081` | `0x23001000000000`   |
| FMASK | `0xc0000084` | `0x257fd5`           |
| EFER  | `0xc0000080` | `0xd01`              |
looking at [x86 MSRs](x86%20MSRs.md) we can parse the results.
# Lab response
now that we have whats inside the MSRs we need to find : 

- What is the name of the function where SYSCALL lands you in the kernel?

since The address inside that MSR **is** the destination. Whe the `SYSCALL` instruction is run, the CPU literally copies the value from that MSR directly into the Instruction Pointer register (`RIP`). look at [x86 syscall and sysret](x86%20syscall%20and%20sysret.md)

for that the setup is:
```
# Create a new list file for the debug repository
echo "deb http://deb.debian.org/debian-debug/ $(lsb_release -cs)-debug main" | sudo tee /etc/apt/sources.list.d/debug.list

# Update your package index
sudo apt update
```

then we install the kernel debug symbol:
```
# Try dbgsym first
sudo apt install linux-image-$(uname -r)-dbgsym

# If that still fails, try the -dbg suffix
sudo apt install linux-image-$(uname -r)-dbg
```

Once installed, the uncompressed kernel with symbols (the `vmlinux` file) should appear here: `/usr/lib/debug/boot/vmlinux-$(uname -r)`

now we can open gdb to that file location:
```
sudo gdb /usr/lib/debug/boot/vmlinux-$(uname -r) /proc/kcore
```

- To make `info symbol` work inside GDB, you have to tell GDB where the kernel actually started.
(not in gdb):
```
# find the offset
sudo grep "_text" /proc/kallsyms

# reload symbolos in gdb
(gdb) symbol-file

# uname -r should be the kernel version
(gdb) add-symbol-file /usr/lib/debug/boot/vmlinux-$(uname -r) 0x<previous instru>

# example for debian
(gdb) add-symbol-file /usr/lib/debug/boot/vmlinux-6.12.63+deb13-amd64 0xffffffff9e400000
```

then:
```
(gdb) info symbol <MSR>
```

output:
```
(gdb) info symbol 0xffffffff9f200080
entry_SYSCALL_64 in section .text
```

- or just do this :
(not in gdb):
```
sudo grep <MSR> /proc/kallsyms
```

output:
```
debian@debian:~$ sudo grep ffffffff9f200080 /proc/kallsyms
ffffffff9f200080 T entry_SYSCALL_64
```

the response is `entry_SYSCALL_64`

---
- What is the first assembly instruction?

we can now disassemble the function in `gdb` using the function name:
```
(gdb) disas entry_SYSCALL_64
Dump of assembler code for function entry_SYSCALL_64:
   0xffffffff9f200080 <+0>:     endbr64
   0xffffffff9f200084 <+4>:     swapgs
```

The response is `endbr64`

In older versions of Linux (or older Intel CPUs), `swapgs` was often the first instruction. However, modern kernels use a security feature called **Intel CET (Control-flow Enforcement Technology)**.

- **`endbr64` (End Branch 64-bit):** This is a "marker." If the CPU jumps into a function and doesn't find this specific instruction at the target address, it triggers a fault. It prevents attackers from jumping into the _middle_ of a function.

- **`swapgs`:** This is the _functional_ first step of the "shift." It's what allows the kernel to start using its own internal memory structures (like the kernel stack).

---
- What is the ring 0 CS segment selector?
for that we need to look inside the `IA32_STAR`  `MSR` (`0xC0000081`) bits `[47:32]`  since this is loaded to CS.

| STAR | `0xc0000081` | `0x23001000000000` |
| ----- | ------------ | ------------------ |
bit `[47:32]` of `0x23001000000000` is `0x10`
CS = `0x10`

- What is the ring 0 SS segment selector?
since SS = (CS + 8) look at [x86 syscall and sysret](x86%20syscall%20and%20sysret.md) then:
SS = `0x18`

---
- What is the ring 3 CS segment selector?
same as we did above just we read from bits `[63:48]` and adds 16:
CS = `0x33` (0x23 + 16)

- What is the ring 3 SS segment selector?
 `IA32_STAR` `MSR` bits `[63:48]` and adds 8:
SS = `0x2b` (0x23 + 8)

---
-  Which segments previously seen in the GDT have now been shown to be used here, and which haven’t?

to dynamically run the vm image we had to do this:
```
qemu-system-x86_64   -kernel /usr/lib/debug/boot/vmlinux-6.12.63+deb13-amd64  -initrd /boot/initrd.img-6.12.63+deb13-amd64   -append "console=ttyS0 nokaslr"   -nographic   -s -S
```
or
```
qemu-system-x86_64 \
  -kernel /boot/vmlinuz-6.12.63+deb13-amd64 \
  -initrd /boot/initrd.img-6.12.63+deb13-amd64 \
  -append "console=ttyS0 nokaslr rdinit=/bin/sh" \
  -nographic \
  -s -S
```

-kernel = the vmlinux we previously installed path
-initrd = RAM disk image pah to find it `ls /boot/initrd.img-*` in debian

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

now we can look at the `gdt` table and retrieve the segments hat the MSRs point to.

```
(gdb) info address gdt_page
```
gives us the address of the first GDT entry.

```
pwndbg> info address gdt_page
Symbol "gdt_page" is static storage at address 0xb000.
```

hen we look at each CS SS in binary and get the offset from it look at the segment selector [Segment selectors and registers](Segment%20selectors%20and%20registers.md)

---
- What is `MSR` `0xC0000083` probably used for based on it’s value?

this is the `CSTAR` `MSR` its value is `0x0`, this means that my system does not support or has not enabled 32-bit `SYSCALL` entry points.

---
- What are the specific bits from `RFLAGS` which are masked out on `SYSCALL`?

To answer exactly which bits are masked out, you need to look at the **IA32_FMASK** Model Specific Register (MSR). Based on your `pwndbg` setup, you can retrieve this value directly from the virtual CPU.

```
debian@debian:~$ sudo rdmsr 0xc0000084
[sudo] password for debian: 
257fd5
```

Now from [x86 syscall and sysret](x86%20syscall%20and%20sysret.md) we see that (`syscall` clears each bit in `RFLAGS` that has its bit set in `IA32_FMASK` `MSR` (`0xC0000084`), (`RFLAGS` &= ~`IA32_FMASK`) ~ means inverted)

hex 0x257fd5 => bin 1001010111111111010101

also when using `qemu`:
```
pwndbg> monitor info registers

CPU#0
RAX=00000006710eccd0 RBX=00000000000011d9 RCX=000000000079c200 RDX=0000000000177514
RSI=0000000000000000 RDI=0000000670f757bc RBP=ffffc90000013dd8 RSP=ffffc90000013d60
R8 =00000000001e3239 R9 =0000000000000000 R10=ffffffff82c64540 R11=0000000000000002
R12=0000000000000001 R13=000000000000123d R14=000000000000001d R15=0000000000000000
RIP=ffffffff81c9bc57 RFL=00000203 [------C] CPL=0 II=0 A20=1 SMM=0 HLT=0
```

RFL = 00000203 hex => bin 1000000011

|      |        |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |     |        |     |     |     |     |     |     |     |     |     |     |     |     |
| ---- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ------ | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bits | 63..32 | 31  | 30  | 29  | 28  | 27  | 26  | 25  | 24  | 23  | 22  | 21  | 20  | 19  | 18  | 17  | 16  | 15  | 14  | 13..12 | 11  | 10  | 9   | 8   | 7   | 6   | 5   | 4   | 3   | 2   | 1   | 0   |
| Flag | -      | -   | -   | -   | -   | -   | -   | -   | -   | -   | -   | ID  | VIP | VIF | AC  | VM  | RF  | 0   | NT  | IOPL   | OF  | DF  | IF  | TF  | SF  | ZF  | 0   | AF  | 0   | PF  | 1   | CF  |
Now every bit set to 1 in the `FMASK` will be cleared in the `RFL`

This is the state of the flags **after** the shift has happened (while the kernel is running).
- **Hex `0x203`** is binary `... 0010 0000 0011`.
- **Bit 0 (Value 1):** Carry Flag (CF) is SET. (Matches the `[------C]` in your dump).
- **Bit 1 (Value 2):** Always 1 in x86.
- **Bit 9 (Value `0x200`):** Interrupt Flag (IF) is **SET**.

**Why is IF (Bit 9) SET if the mask cleared it?** This is a great observation. When `SYSCALL` happens, the CPU clears the IF bit (disabling interrupts). However, very early in the kernel entry code (after the `swapgs` you saw earlier), the Linux kernel manually runs an instruction (like `STI`) to **re-enable interrupts**.

#lab
