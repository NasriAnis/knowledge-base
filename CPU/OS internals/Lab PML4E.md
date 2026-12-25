# setup
since i use virt-manager:
### Step 1: Install Required Tools on Ubuntu Host

- Update packages: sudo apt update
- Install GDB (multi-arch for x86_64 Windows): sudo apt install gdb gdb-multiarch
- Install virt-manager if not already: sudo apt install virt-manager qemu-kvm libvirt-clients libvirt-daemon-system bridge-utils (restart if prompted: sudo systemctl restart libvirtd)
- Ensure your user is in the libvirt group: sudo adduser $USER libvirt (log out/in to apply).

### Step 2: Configure the Windows VM for GDB Debugging

- Open virt-manager (search for "Virtual Machine Manager" or run virt-manager).
- Select your Windows VM > Right-click > Shut down if running.
- Edit VM details: Right-click > Edit (or Open > Overview tab).
- Switch to the XML tab (bottom left: "XML").
- Add this snippet just before the closing </domain> tag (this passes QEMU args for the GDB stub):

```
<qemu:commandline xmlns:qemu="http://libvirt.org/schemas/domain/qemu/1.0">
  <qemu:arg value='-s'/>
</qemu:commandline>
```
    
- -s enables the GDB server on tcp::1234 (shorthand for -gdb tcp::1234).
- Optional: Add <qemu:arg value='-S'/> if you want QEMU to pause at boot until GDB connects (useful for early kernel debugging; remove after testing).
- Apply changes: Click Apply > Yes to confirm.
- If XML editing fails (permissions), use virsh from terminal:
    - Find VM name: virsh list --all
    - Edit: virsh edit your-vm-name (use vi/nano to insert the snippet as above).
- Start the VM: Right-click > Run (let Windows boot normally).

### Step 3: Connect GDB on the Host

- Open a terminal on Ubuntu.
- Start GDB: gdb-multiarch (or gdb if it supports x86_64-remote).
- Set architecture (for Windows x86_64 kernel):
```
(gdb) set architecture i386:x86-64
```
    
- Connect to QEMU's GDB stub:
```
(gdb) target remote localhost:1234
```
    
    - If successful: "Remote debugging using localhost:1234" (might show current instruction).
- To interrupt the running kernel (if not paused with -S): Press Ctrl+C in GDB.
- Now you're attached to the live guest kernel at hardware level!

### Step 4: Inspect Registers Like CR3

- View all registers (including control registers like CR3):
```
(gdb) info all-registers
```
    
    - Scroll to find cr3 (e.g., "cr3 0x12345678").
- Or specifically:
```
(gdb) print/x $cr3
```
    
    - Prints CR3 in hex (e.g., $1 = 0x12345678). Use /d for decimal if needed.
- Other useful commands:
    - info registers (general-purpose registers like rax, rip).
    - x/10i $pc (disassemble 10 instructions at program counter).
    - stepi or nexti (single-step instructions).
    - hbreak *0xaddress (hardware breakpoint at address; find addresses via disassembly).
    - continue (resume execution).
    - detach (detach without quitting; VM resumes).
- To exit: quit (detaches and stops GDB; VM keeps running).
---
## Lab Instructions

1. Run `lm l` in WinDbg and get the base address where “nt” (the NT Kernel) is loaded.
2. Run `!pte <nt base address>`, and save the output. You’ll need it for subsequent labs.

## Lab Questions to Answer

1. Which of the P, R/W, U/S, and XD bits are set in the PML4E? (Labeled PXE in WinDbg)
2. What is the **_physical address_** of the Page Directory Pointer Table based on the PML4E?
---
# Solution
In the context of the lab shown in your screenshot, we use the base address of the kernel (`nt`) because it serves as a known, valid **Virtual Address (VA)** that allows us to walk through the paging structures from the top down.

first to view `nt` the base kernel image we do :
- In the Windows guest VM, download Process Explorer from the official site: microsoft.com/en-us/sysinternals/downloads/process-explorer (click "Download Process Explorer" – it's a ZIP file).
- Extract the ZIP (e.g., to Desktop) and run procexp64.exe as Administrator (right-click > Run as administrator).
- In Process Explorer:
    - Find the "System" process (PID usually 4) in the list.
    - Select it > View > Lower Pane View > DLLs (or press Ctrl+D).
    - In the lower pane, scroll to find ntoskrnl.exe (it might be near the top).
    - Look at the "Base Address" column – that's your <nt_base> (e.g., 0xfffff800`02200000 in hex).

in our case:
![](../../Files/Attachments/Screenshot%20from%202026-01-26%2020-21-11.png)
 we can see its (0xFFFFF80246800000).

---
second we will need to see whats inside the CR3:
```
(gdb) print/x $cr3
$1 = 0x7eb6a000
```

This step is all about manually "walking" (navigating) the x86_64 page tables in memory to understand how Windows translates a virtual address (VA) like your (e.g., 0xfffff80246800000 from Process Explorer) into a physical address. In WinDbg, the !pte command does this automatically, but in GDB, we do it by hand using math and memory reads. This mimics how the CPU's MMU (Memory Management Unit) resolves addresses using 4-level paging (PML4 → PDPT → PD → PT).

Quick Background: Why Page Tables and Indices?
- Windows (like most OSes) uses **virtual memory** to isolate processes and manage RAM. The kernel's VA (like 0xfffff80246800000) isn't a real physical address—it's translated via multi-level tables starting from CR3 (a CPU register holding the physical base of the top-level table, PML4).
- A 64-bit VA is split into parts (bits):
    - Bits 47-63: Sign extension (usually 0xffff... for kernel).
    - Bits 39-47: PML4 index (9 bits, 0-511).
    - Bits 30-38: PDPT index (9 bits).
    - Bits 21-29: PD index (9 bits).
    - Bits 12-20: PT index (9 bits).
    - Bits 0-11: Offset within the 4KB page.
- Each "index" is like an array offset: Multiply by 8 (entry size) and add to the current table's physical base to get the next entry.

**Get the PML4 Physical Base from CR3**:
```
(gdb) print/x $cr3
```

- What happens? This prints the value of the CR3 register in hex (e.g., $1 = 0x1a7000). CR3 points to the **physical address** of the PML4 table (top level).
- Why mask it? print/x $cr3 & 0xfffffffffffff000
    - CR3's low 12 bits might hold extras (like PCID for process context). We mask (&) to zero them out, leaving the pure physical base (aligned to 4KB). Example: If CR3 is 0x1a7001, masking gives 0x1a7000.
- This <pml4_base> is where the PML4 table lives in physical RAM.

**Extract the Page Table Indices from the VA**:
- Why? The VA's bits tell us which "slot" (index) to look in at each table level. We extract them by shifting right (>>) to move the bits into place, then masking (& 0x1ff) to keep only the lowest 9 bits (0x1ff = 511 in decimal).
- For your specific <nt_base> = 0xfffff80246800000:
    - PML4 index: Shift right by 39 bits (drops lower bits), mask to 9 bits.
    - PDPT index: Shift by 30, mask.
    - PD index: Shift by 21, mask.
    - PT index: Shift by 12, mask.
- Run these in GDB (copy-paste, replacing if needed):
```
(gdb) print/x (0xfffff80246800000 >> 39) & 0x1ff  # PML4
(gdb) print/x (0xfffff80246800000 >> 30) & 0x1ff  # PDPT
(gdb) print/x (0xfffff80246800000 >> 21) & 0x1ff  # PD
(gdb) print/x (0xfffff80246800000 >> 12) & 0x1ff  # PT
```

| **Level** | **Bits** | **Shift Amount** |
| --------- | -------- | ---------------- |
| **PML4**  | 47:39    | `>> 39`          |
| **PDPT**  | 38:30    | `>> 30`          |
| **PD**    | 29:21    | `>> 21`          |
| **PT**    | 20:12    | `>> 12`          |
output:
```
(gdb) print/x (0xfffff80246800000 >> 39) & 0x1ff
$2 = 0x1f0
(gdb) print/x (0xfffff80246800000 >> 30) & 0x1ff
$3 = 0x9
(gdb) print/x (0xfffff80246800000 >> 21) & 0x1ff
$4 = 0x34
(gdb) print/x (0xfffff80246800000 >> 12) & 0x1ff
$5 = 0x0
```

Compute PML4E physical address: pml4_base = $cr3 & 0xfffffffffffff000; pml4e_phys = pml4_base + (pml4_index * 8):
```
(gdb) print/x ($cr3 & 0xfffffffffffff000) + (<pml4_index> * 8)
$6 = 0x7eb6af80
```

Read the PML4E value from physical memory (using QEMU monitor, as GDB's "x" reads virtual):
```
(gdb) monitor xp /1gx <pml4e_phys>
000000007eb6af80: 0x0000000000000000
```
this is your PML4E value, aka "PXE contains" in the lab / its zero idk why, could be simpler inside windbg.

this is surely due to KPTI kernel page table isolation.

(Optional: Continue the walk for full !pte equivalent)
- PDPT base phys = PML4E & 0xfffffffffffff000
- PDPTE phys = PDPT base + (PDPT index * 8)
- Read: monitor xp /1gx <pdpte_phys> → PDPTE value
- PD base = PDPTE & 0xfffffffffffff000
- PDE phys = PD base + (PD index * 8)
- Read: monitor xp /1gx <pde_phys> → PDE value
- PT base = PDE & 0xfffffffffffff000 (or if PS=1 in PDE, it's a 2MB page)
- PTE phys = PT base + (PT index * 8)
- Read: monitor xp /1gx <pte_phys> → PTE value
- Final phys page = PTE & 0xfffffffffffff000 + (VA & 0xfff)
---
Analyze the PML4E as a PML4E (PXE):
binary of the PLM4E is `0x0` => `0b0`
PXE is the PML4E in windbg.

---
From the PML4E binary (least significant bit 0 to most 63):

- P (Present): Bit 0 – Usually 1 (set) if mapped.
- R/W (Read/Write): Bit 1 – Usually 1 (set) for kernel (write allowed).
- U/S (User/Supervisor): Bit 2 – Usually 0 (not set) for kernel (supervisor-only).
- XD (eXecute Disable): Bit 63 – Often 0 (not set) for executable kernel code, but check your value.
---
- The PDPT physical base is encoded in PML4E bits 51:12 (PFN shifted left by 12).
- Calculate in GDB:
```
(gdb) print/x <pml4e_value> & 0xfffffffffffff000
```
    
- Output: e.g., 0x1a71000 (this is the physical address of the PDPT).
---
solutions can be found in : [here](https://www.youtube.com/watch?v=XwTRh96Po-Y)

#lab
