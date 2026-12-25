![](../../Files/Attachments/Pasted%20image%2020260225055429.png)

- Memory hierarchy : access to data / instruction in cache is much faster than those to physical memory
- Caching is available in all operating modes, including SMM
- Caching type for a physical memory range is defined in Memory Type Range Registers (MTRRs) that is a type of MSR
- Typically configured by the BIOS but can also be configured by the operating system as needed 

![](../../Files/Attachments/Pasted%20image%2020260225055931.png)

### Memory caching types
Physical memory ranges can be defined as having one of these types of caching properties :

![](../../Files/Attachments/Pasted%20image%2020260225060251.png)

#### WriteBack
- The point of "writeback" caching is to reduce the amount of bus traffic between the processor and memory
- Reads come from cache lines on cache hits
- Writes are performed in the cache and _not_ immediately written/flushed to memory
- Both read and write misses cause cache fill
- Modified cache lines are written back to memory at a later time*
- Simply put, reading/writing from/to a memory region (defined as WriteBack cached) the CPU will prefer to use the cached copy as much as possible

So :

![](../../Files/Attachments/Pasted%20image%2020260225060914.png)

we can see that when an SMI occur the SMM code is cached into the CPU, so an attacker could write to this cached SMRAM cache and the next time that the CPU enter SMM its going to use the compromised cache
#### The Fix: SMRRs

- System-Management Range Registers (SMRRs) that are a type of MSR
- Provides a PHYSBASE/PHYSMASK pair just like MTRRs
- Prevents the kind of attack that we just saw in the preceding example
- Defines the memory type (caching) for the SMRAM range
- SMRRs can be written to only when the processor is in SMM
- SMRR takes priority over MTRR in case of overlapping ranges

![](../../Files/Attachments/Pasted%20image%2020260225061340.png)

- When the processor is in SMM:
    - Memory accesses to this range will use the memory type defined in SMRR_PHYSBASE
- When the processor is not in SMM:
    - Memory reads return 0xFF
    - Memory writes are ignored
    - Memory type is Uncacheable

Older systems doesnt support SMRR : IA32_MTRRCAP

https://www.youtube.com/watch?v=EXafZHBnZkw

---
### The Caching Attack (the problem SMRR solves)

Discovered around **2008-2009** by researchers (Loic Duflot, and later Rafal Wojtczuk & Joanna Rutkowska).

The attack worked like this:

**1. The chipset blocks direct memory reads to SMRAM — but the CPU cache doesn't know that.**

**2.** An attacker from ring 0 (OS kernel level) would:

- Set up a **variable range MTRR** (the ones at `0x200–0x20F` you saw) to mark the SMRAM physical address range as **Writeback cacheable**
- Trigger an SMI, forcing the CPU into SMM mode
- While in SMM, the CPU fetches SMRAM contents and they get **loaded into the L1/L2 cache**
- SMM finishes, CPU returns to normal mode
- Now the attacker reads that physical address — the chipset blocks it, **but the cache returns the data** because the cache doesn't check chipset access controls

**3. Result: The attacker just read secret SMM code and data from cache.**

Even worse — you could do the **write variant**:

- Mark SMRAM as writeback cacheable via MTRRs
- Write malicious data to that address from ring 0
- It lands in cache
- Trigger an SMI
- SMM code runs, fetches "its" memory, **gets your malicious data from cache instead**
- You just hijacked SMM execution

This is catastrophic because SMM is the most privileged code on the machine

### Why MTRRs Couldn't Fix This Themselves

The variable MTRRs at `0x200–0x20F` are **writable from ring 0** (OS kernel). So the attacker themselves sets the MTRR to make SMRAM cacheable. You can't use MTRRs to protect against an attacker who can write MTRRs.

The firmware could try to lock MTRRs but it's complex and fragile.

### What SMRR Does (the solution)

Intel introduced SMRR as a **hardware enforcement mechanism** specifically for this problem:

**SMRR defines a range of physical addresses that can ONLY be cached while the CPU is in SMM mode.**

The rules are:

- When CPU is **in SMM**: normal caching applies to SMRR range
- When CPU is **not in SMM**: any cache fill or access to the SMRR range is **blocked at the CPU level**, regardless of what the MTRRs say

So even if an attacker sets MTRRs to make SMRAM writeback cacheable:

- The CPU itself enforces: "you are not in SMM, you cannot cache or read from this range"
- The attack is dead because the cache fill never happens

**SMRR operates below the OS.** It is:

- Set by firmware during boot
- Locked so the OS cannot modify it
- Enforced by the CPU microarchitecture, not the chipset
