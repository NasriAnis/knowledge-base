## Lab Instructions:

1. Break in WinDbg. Look at the cr3 register in the registers window, or with a command like `dx @cr3,b`.

## Lab Questions to Answer:

1. Pause and continue WinDbg, and look at the CR3 each time. Do you see it changing? What part(s) specifically changed? (You’ll need to write down a few values.)
---
# the setup
As we did in previous labs:

```
qemu-system-x86_64   -kernel /usr/lib/debug/boot/vmlinux-6.12.63+deb13-amd64  -initrd /boot/initrd.img-6.12.63+deb13-amd64   -append "console=ttyS0 nokaslr"   -nographic   -s -S
```

then:
```
gdb /usr/lib/debug/boot/vmlinux-6.12.63+deb13-amd64
(gdb) target remote :1234
(gdb) continue
```

we get the value of cr3:
```
pwndbg> info registers cr3
cr3   0x2c22000     [ PDBR=11298 PCID=0 ]
```

as we saw in [Page table entries](Page%20table%20entries.md) and in [Lab CR3](Lab%20CR3.md):
```
MAXPHYADDR (Physical Address Bits): 36
MAXLINADDR (Linear Address Bits):   48
```

`0x2c22000` to binary is : `0b10110000100010000000000000`

---
To be abel to see the value in `cr3` at different moment we can use `bpftrace` the modern standard for live Linux introspection. It doesn't stop the kernel; it samples it:

```
sudo apt update
sudo apt install bpftrace
```

then:
```
# prints mm->pgd: the kernel virtual address of the PML4, not the physical address held in CR3
sudo bpftrace -e 'tracepoint:raw_syscalls:sys_enter { printf("CPU %d | CR3: 0x%lx\n", cpu, curtask->mm->pgd); }'
```

output:
```
CPU 0 | CR3: 0xffff99aa450ee000
CPU 1 | CR3: 0xffff99aa4717e000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 1 | CR3: 0xffff99aa4717e000
CPU 1 | CR3: 0xffff99aa4717e000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 1 | CR3: 0xffff99aa43168000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 1 | CR3: 0xffff99aa43168000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 1 | CR3: 0xffff99aa4717e000
CPU 1 | CR3: 0xffff99aa4717e000
CPU 1 | CR3: 0xffff99aa46404000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 0 | CR3: 0xffff99aa450ee000
CPU 0 | CR3: 0xffff99aa450ee000
```

we will look at some value :
```
CPU 1 | CR3: 0xffff99aa4717e000
CPU 1 | CR3: 0xffff99aa46404000
```

binary:
```
b1111111111111111100110011010101001000111000101111110000000000000
b1111111111111111100110011010101001000110010000000100000000000000
```

the difference begin in the 12th bit to the 24th.

---
# Other ways
```
# Create a folder for the lab
mkdir ~/kernel-lab && cd ~/kernel-lab

# Create a 2GB virtual disk
qemu-img create -f qcow2 debian-lab.qcow2 2G

# Download a kernel and initrd directly (if you don't have them)
# Usually, you can copy yours from /boot/
cp /boot/vmlinuz-$(uname -r) ./vmlinuz
cp /boot/initrd.img-$(uname -r) ./initrd.img

# Example updated command
qemu-system-x86_64 \
  -kernel ./vmlinuz \
  -initrd ./initrd.img \
  -append "console=ttyS0 nokaslr root=/dev/sda1" \
  -hda your_debian_disk.qcow2 \
  -nographic -m 1024 -s -S
```

then 
```
gdb ./vmlinuz
(gdb) target remote :1234
```

#lab
