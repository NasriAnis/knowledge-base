## PDPTE

https://www.youtube.com/watch?v=HYGz1LzoTTE
https://www.youtube.com/watch?v=f06jeacOtp4

## PDE

https://www.youtube.com/watch?v=r-ybM801-AY
https://www.youtube.com/watch?v=QpEdwbq0B_0
### takeaways
bits `[59-62]` of an entry that maps a page are the protection key. The PCID (process context ID, used by the Meltdown mitigations) is in bits `[0-11]` of CR3.

## PTE

https://www.youtube.com/watch?v=6xVgf11InLA
https://www.youtube.com/watch?v=eth5d5Yngow
### Lab Instructions

1. Break into the debugger
2. Take note of which processor your VM is broken into. It will be the `#` in the `#:kd >` prompt.
3. Run `!ms_gdt` and then go find the address of the Task State Segment (TSS) referenced in the GDT for that specific processor core.
4. Run `!pte <TSS address>`

### Lab Questions to Answer

1. Which of the P, R/W, U/S, G, D, and XD bits are set in the PTE?
2. What’s the **_physical address_** of the 4KB frame that address maps to?
---
Using the same setup as [Lab PML4E](Lab%20PML4E.md):

---
**WinDbg:** You look at the prompt `0:kd>` (where 0 is the core). **GDB:** Use `info threads`.

1. Press `Ctrl+C` to break into the debugger.    
2. Run:
```
info threads
```
3. The line with the asterisk `*` indicates the current processor (thread) you are broken into.

output:
```
(gdb) info threads
  Id   Target Id                    Frame 
  1    Thread 1.1 (CPU#0 [running]) 0xfffff8022580097b in ?? ()
  2    Thread 1.2 (CPU#1 [running]) 0xfffff80225d43799 in ?? ()
  3    Thread 1.3 (CPU#2 [halted ]) 0x000000007eb6b034 in ?? ()
  4    Thread 1.4 (CPU#3 [halted ]) 0x000000007eb6b034 in ?? ()
* 5    Thread 1.5 (CPU#4 [halted ]) 0x000000007eb6b034 in ?? ()
```

The line with the asterisk `*` indicates the current processor (thread) you are broken into.

---
other way To find the PTE entry:

To answer the specific questions about the **G, D, and XD bits**, you usually need the **raw 64-bit PTE value**. Since `!pte` isn't available and `pwndbg` failed, we have to act like the CPU and walk the table manually.

Here is the path for Virtual Address: `fffff8022a88c000` **CR3 (Page Map Level 4 Base):** `00000002648ad000` (from your logs)

We need to break down the Virtual Address to find the indices:
- **PML4 Index:** `0x1F0` (Offset: `0xf80`)
- **PDPT Index:** `0x002` (Offset: `0x10`)
- **PD Index:** `0x055` (Offset: `0x2a8`)
- **PT Index:** `0x088` (Offset: `0x440`)
##### Step A: Read the PML4 Entry
We start at CR3 (`2648ad000`) + Offset `f80`.
```
monitor xp/gx 0x2648adf80
```

- **Result:** You will get a value like `0x00000001aabbcc67`.
- **Action:** Take the top part (the physical address). Ignore the last 3 hex digits (flags). Let's call this `NEXT_PA`.
##### Step B: Read the PDPT Entry
Take `NEXT_PA` from Step A + Offset `0x10`.
```
monitor xp/gx <NEXT_PA_PLUS_0x10>
```

- **Action:** Take the address part again. Call this `NEXT_PA`.
##### Step C: Read the Page Directory (PD) Entry
Take `NEXT_PA` from Step B + Offset `0x2a8`.
```
monitor xp/gx <NEXT_PA_PLUS_0x2a8>
```

- **Action:** Take the address part again. Call this `NEXT_PA`.
##### Step D: Read the Page Table (PTE) Entry
Take `NEXT_PA` from Step C + Offset `0x440`.
```
monitor xp/gx <NEXT_PA_PLUS_0x440>
```

- **THIS VALUE IS YOUR ANSWER.**
- The output (e.g., `0x800000000748c063`) is the raw PTE.

#lab
