https://www.youtube.com/watch?v=jasvzZd8kbU

https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1/block-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1+type@sequential+block@002f4512c8e14ddca219ac7070115273/block-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1+type@vertical+block@911e030bcf134dc6a77296963e0aafa3

1. Run `dq idtr L10` and hand-parse the first 8 IDT descriptors, according to the Interrupt Descriptor format in the slides.
2. Why is a `dq idtr L10` printing out _8_ descriptors, not 16?
3. Which entries (if any) are Interrupt Gates and which are Trap Gates?
4. What is the target far pointer for each entry?
5. Which entries (if any) use the IST?
6. What is the target RSP address where saved state will be stored for each entry?
7. Which entries have a DPL of 3 so user-space can call them?

first i will not use windbg (dont have  the power of make a nested VM and since i have a debian server i will use it):
### Setup :
In a normal operating system like your Debian host, the hardware protects the **IDT** and **GDT**. If you tried to read them directly, the CPU would trigger a fault to stop you.

```
qemu-system-x86_64 -kernel /boot/vmlinuz-$(uname -r) -nographic -monitor stdio -serial none -s -S
```

We used QEMU because it acts as the "motherboard" and "CPU." Since QEMU is just a program running on your Debian, it has "God Mode" over the virtual CPU.

`-s` opens a "backdoor" (a gdbserver) so we can look at the brain of the CPU, and `-S` freezes time so nothing changes while we are looking at it.

in another terminal:
```
gdb
(gdb) target remote :1234
```

now we connected and we can view registers and memory freely.

before jumping o something else we type :
```
(gdb) c
(gdb) ctrl+C
```
to let the CPU run and let the OS get out of real mode.
### Lab :
after setting up everything, in the qemu terminal we type `info registers` o get a view of all registers. Then we search for IDT:
```
(qemu) info registers

CPU#0
RAX=00000008e714f024 RBX=0000000000002280 RCX=000000000079c264 RDX=00000000001ac1e2
RSI=0000000000000000 RDI=00000008e6fa2e42 RBP=ffffbb3fc0013dd8 RSP=ffffbb3fc0013d60
R8 =00000000001e3251 R9 =0000000000000000 R10=ffffffff89c64388 R11=0000000000000002
R12=0000000000000000 R13=00000000000022e4 R14=0000000000000049 R15=0000000000000000
RIP=ffffffff88c9bc57 RFL=00000283 [--S---C] CPL=0 II=0 A20=1 SMM=0 HLT=0
ES =0000 0000000000000000 00000000 00000000
CS =0010 0000000000000000 ffffffff 00af9b00 DPL=0 CS64 [-RA]
SS =0018 0000000000000000 ffffffff 00cf9300 DPL=0 DS   [-WA]
DS =0000 0000000000000000 00000000 00000000
FS =0000 0000000000000000 00000000 00000000
GS =0000 ffff9c8787a00000 00000000 00000000
LDT=0000 0000000000000000 00000000 00008200 DPL=0 LDT
TR =0040 fffffe5d0212b000 00004087 00008900 DPL=0 TSS64-avl
GDT=     fffffe5d02129000 0000007f
IDT=     fffffe0000000000 00000fff / here it is
```

as we saw in [Interrupt Descriptor Table (IDT)](Interrupt%20Descriptor%20Table%20%28IDT%29.md) the first part is the linear address (high memory kernel address for x86-64 long mode). the second part is the limit means the table is 4096 bytes long ($4 \text{ KB}$), which is the standard size for an IDT containing 256 entries of 16 bytes each.

now we jump to the GDB terminal where we paste the command `x/16gx 0xfffffe0000000000` that will show us 16 quad-words.

we get:
```
(gdb) x/16gx 0xfffffe0000000000
0xfffffe0000000000:     0x99008e0000101030      0x00000000ffffffff
0xfffffe0000000010:     0x99008e0300101370      0x00000000ffffffff
0xfffffe0000000020:     0x99008e0200101d90      0x00000000ffffffff
0xfffffe0000000030:     0x9900ee0000101240      0x00000000ffffffff
0xfffffe0000000040:     0x9900ee0000101050      0x00000000ffffffff
0xfffffe0000000050:     0x99008e0000101070      0x00000000ffffffff
0xfffffe0000000060:     0x99008e0000101220      0x00000000ffffffff
0xfffffe0000000070:     0x99008e0000101090      0x00000000ffffffff
```

---

Hand-parsing:
Since from [Interrupt Descriptor Table (IDT)](Interrupt%20Descriptor%20Table%20%28IDT%29.md) we know how the format of the interrupt gate descriptor is made we can parse.

Let's look at the first row: `0x99008e0000101030` (Low 64-bits) and `0x00000000ffffffff` (High 64-bits).

since we search in bits and not in hex we will first find the proximate value in hex using (the bit we search for / 4)then translate the hex to binary and count in binary

Target Far Pointer (Offset): (since every hex digit is 4 bits in size)
The address of the code that runs when this interrupt hits is split up.
- **Bits 0-15:** `1030`
- **Bits 48-63:** `9900`
- **Bits 64-95:** `ffffffff`
- **Combined Address:** `0xffffffff99001030`

IST (Interrupt Stack Table)
Look at bits 32-34 (the 9th hex digit from the right of the first quad-word).
- Your value is the last `0` of `0x99008e0`.
- **Result:** IST is **not used** for this entry.

Type (Interrupt vs Trap Gate)
Look at bits 40-43 (the 11th hex digit from the right).
- In `0x99008e...`, that digit is **`e`**.
- **Binary `1110` (0xE):** This is an **Interrupt Gate**. (If it were `f`, it would be a Trap Gate).

DPL (Descriptor Privilege Level)
Look at bits 45-46. This is part of that same hex digit `8e`.
- `8e` in binary is `1000 1110`.
- Bits 45-46 are the `00` inside that byte.
- **Result:** **DPL 0** (Kernel only). User-space cannot trigger this manually.

p (present bit)
look at the 47th bit : 1001100100000000==1==0001110
- 1 so present bit = 1

| **Row** | **Target Address**   | **IST** | **Type**  | **DPL** | **P (Present)** |
| ------- | -------------------- | ------- | --------- | ------- | --------------- |
| **0**   | `0xffffffff99001030` | 0       | Interrupt | 0       | 1 (Yes)         |
| **1**   | `0xffffffff99001370` | **3**   | Interrupt | 0       | 1 (Yes)         |
| **2**   | `0xffffffff99001d90` | **2**   | Interrupt | 0       | 1 (Yes)         |
| **3**   | `0xffffffff99001240` | 0       | Interrupt | **3**   | 1 (Yes)         |
| **4**   | `0xffffffff99001050` | 0       | Interrupt | **3**   | 1 (Yes)         |
| **5**   | `0xffffffff99001070` | 0       | Interrupt | 0       | 1 (Yes)         |
| **6**   | `0xffffffff99001220` | 0       | Interrupt | 0       | 1 (Yes)         |
| **7**   | `0xffffffff99001090` | 0       | Interrupt | 0       | 1 (Yes)         |

---

Why 8 descriptors, not 16 ?????????????
Your command `x/16gx` asked for 16 quad-words.
- GDB displayed 8 rows.
- Each row contains 2 quad-words ($2 \times 8 \text{ bytes} = 16 \text{ bytes}$).
- Total memory shown: $8 \text{ rows} \times 16 \text{ bytes} = 128 \text{ bytes}$.
- Since 1 descriptor = 16 bytes, you are looking at exactly **8 descriptors** (Interrupts 0 through 7).

---

Which entries (if any) are Interrupt Gates and which are Trap Gates?

To spot whether an entry is an **Interrupt Gate** or a **Trap Gate**, you have to look at the **Type** field, which is located in the **first quad-word** of the descriptor. Specifically, you are looking at bits **40 through 43**.

- **Interrupt Gate:** The value is **`e`** (binary `1110`).
- **Trap Gate:** The value is **`f`** (binary `1111`).

so all are interrupt gates.

---

What is the target far pointer for each entry?
this was done in the table above.

---

Which entries (if any) use the IST?
row 1 and 2 uses it, look table above.

---

What is the target RSP address where saved state will be stored for each entry?

| **Row** | **IST Index** | **Target RSP Behavior**                                                                                   |
| ------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| **0**   | **0**         | Shifts to **RSP0** (from the TSS) if coming from user space, stays on the **current stack** if already in the kernel. |
| **1**   | **3**         | Shifts to the address stored in **IST[3]** of the TSS.                                                    |
| **2**   | **2**         | Shifts to the address stored in **IST[2]** of the TSS.                                                    |
| **3**   | **0**         | Shifts to **RSP0** (from the TSS) if coming from user space, stays on the **current stack** if already in the kernel. |
| **4**   | **0**         | Shifts to **RSP0** (from the TSS) if coming from user space, stays on the **current stack** if already in the kernel. |
| **5**   | **0**         | Shifts to **RSP0** (from the TSS) if coming from user space, stays on the **current stack** if already in the kernel. |
| **6**   | **0**         | Shifts to **RSP0** (from the TSS) if coming from user space, stays on the **current stack** if already in the kernel. |
| **7**   | **0**         | Shifts to **RSP0** (from the TSS) if coming from user space, stays on the **current stack** if already in the kernel. |
How to find the actual address :
Since you are in a live QEMU environment, you can actually see these addresses! You need to find the **TSS** address first.

1. **In QEMU Monitor:** Type `info registers`.
2. **Look for `TR` (Task Register):** This contains the address of the TSS.
	- example TR = `0040 fffffe651a903000 00004087 00008900`
	- base address is `0xfffffe651a903000`
	- look at [Task State Segment (TSS)](Task%20State%20Segment%20%28TSS%29.md)
3. **Calculate the offset:**
    - `IST[1]` is at `TR_base + 36` bytes.
    - `IST[2]` is at `TR_base + 44` bytes.
    - `IST[3]` is at `TR_base + 52` bytes.
4. **In GDB:** Use your `dq` equivalent to see the stack address:

```
# To see the target RSP for Row 1 (IST 3):
x/gx <TR_base_address> + 52
```

result:
```
(gdb) x/gx 0xfffffe651a903000 + 52
0xfffffe651a903034:     0xfffffe651a911000
```

---

Which entries have a DPL of 3 so user space can call them?
from above table entry : 3 and 4

---

#lab
