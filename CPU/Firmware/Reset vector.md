## What is a Reset Vector ?
"In computing the reset vector is the default location a central processing unit will go to find the first instruction it will execute after a reset"

"in modern x86 systems, the reset vector is physical memory address `0xFFFFFFF0` and the processor starts execution in Real Address Mode"

More thing about it can be found in Chapter 2 system architecture overview, chapter 9 Processors management and initialization, chapter 20 8086 emulation all in Intel manual Volume 3

when looking at this :
![Pasted image 20260107170833](../../Files/Attachments/Pasted%20image%2020260107170833.png)

we can see a bunch of reset, if a reset occurs all of them leads to real mode (firmware)
### What is Real mode
the original 8086/8088 16-bit operating mode intel processors, also called Real Address Mode in the intel SDM.

it was the only operating mode until protected mode was introduced in the intel 80286, it continues to exist today for backward compatibility. Modern BIOSes tent to try and get out of Real mode.

## Registers and segmentation at reset

##### In intel
information can be found in the intel manual (11-2 Vol. 3A)
##### In simics
- EAX, EBX, ECX, EBP, ESI, EDI, ESP are all reset to 0
- EDX contains the CPU stepping identification same returned info in EAX when CPUID is called with EAX initialized to 1
- the base registers are 0 with he exception of CS which is initialized with 0xF000
- IP since its 16bit mode is initialized with 0xFFF0
	- CS:IP = 0xF000:FFF0
- EFLAGS is 0x00000002
	- only hard coded bit 1 is asserted.

##### Note about CS base
we saw in 64 bit mode since segmentation is not used the same way in 64 bit and 32 bit the hidden portions bases are hardcoded to 0 [Segment selectors and registers](../OS%20internals/Segment%20selectors%20and%20registers.md) 

in our simics (x86 simulator) we see that the base is not 0 when reset.

we see that the base in the hidden part of the CS selector is FFFF0000 that means when added to an instruction pointer it will be in the FFFF range.

why adding the instruction pointer to the base ? "The segment selector can be specified either implicitly or explicitly, the most common method of specifying a segment selector is to load it in a segment register and then allow the processor to select register implicitly, depending on the type of the operation performed. the processor automatically chooses a segment according to the rules given n the table 3-5."

![](../../Files/Attachments/Pasted%20image%2020260204052549.png)

when instruction are executed by the processor behind the scene its always implicitly using the CS register.

that mean when we are execution code in the reset vector the CS.BASE is added to EIP in order ti yield the actual location that will be accessed

- CS.BASE is pre set to 0xFFFF_0000 upon CPU reset/power up
- EIP set to 0x0000_FFF0 so CS.BASE + EIP = 0xFFFF_FFF0 (4GB - 16 B) where the processor starts.

So when you see reference to CS:IP upon power up looking (when disassembling in 16 bit mode) like 0xF000:FFF0 now you know how it really translated through the reset vector at 0xFFFF_FFF0 because the disassemble doesn't now whats inside the base since its hidden. but simics does.

![](../../Files/Attachments/Pasted%20image%2020260204053758.png)

### The Why's
#### 1. What “hidden portions” of segment registers are

In x86, each segment register (CS, DS, SS, ES, FS, GS) has:

- **Visible part** → the selector (what you see with `mov cs, …`)

- **Hidden part (descriptor cache)** → loaded from the GDT/LDT:
    - Base
    - Limit
    - Access rights

In **32-bit protected mode**, this hidden base is crucial:
`linear address = segment_base + offset`

---
#### 2. Segmentation was powerful… but painful

In 32-bit mode:
- Every memory access involved:
    - Segment lookup
    - Base addition
    - Limit checking

- OS kernels had to manage:
    - Flat vs non-flat models
    - Different segment bases per process

- It complicated:
    - Context switching
    - Compiler
    - Memory models
    - Hardware pipelines

By the time x86-64 was designed:
- **Paging had completely won**
- Segmentation was seen as **legacy baggage**

---
#### 3. x86-64 design goal: “flat address space”

The core idea of 64-bit mode was:
> **Paging does all memory isolation and layout. Segmentation is mostly gone.**

So AMD/Intel intentionally:
- **Disabled segmentation for code and data**
- Kept only what was absolutely needed for compatibility and security   

---
#### 4. What exactly happens in 64-bit mode

In **long mode (64-bit)**:
##### For CS, DS, ES, SS:

- **Base is forced to 0**
- **Limit is ignored**
- **No segmentation-based address translation**

So:
`linear address = offset   (no base added)`

This is why you often see:
> “CS base is hardcoded to 0 in 64-bit mode”

It’s not just CS — it’s **all normal segments**.

---
#### 5. Why CS _must_ be 0 specifically

If CS had a non-zero base:
- Instruction pointer (RIP) would become:
    `RIP + CS.base`

- This would:
    - Break position-independent code
    - Complicate pipelines and branch prediction
    - Reintroduce segmentation complexity

By forcing CS.base = 0:
- RIP is a **true linear address**
- Code sees a **flat, clean memory model**
- Paging alone controls memory mapping

---
#### 6. Why FS and GS are the exceptions

You might ask:
> If segmentation is “gone”, why do FS and GS still have bases?

Because they solve a **very specific problem efficiently**:
- Thread-local storage (TLS)
- Per-CPU data (in kernels)

So in 64-bit mode:
- **FS.base and GS.base are still used**
- But they are loaded via **MSRs**, not GDT entries

This avoids:
- Segment switching
- GDT complexity
- Performance penalties

---
#### 7. Security and simplicity reasons

Hardcoding CS.base = 0:
- Prevents weird segmentation tricks
- Eliminates an entire class of bugs and exploits
- Makes hardware verification simpler
- Makes OS kernels simpler

All modern OSes (Linux, Windows, BSD):
- Use **flat segmentation**
- Rely **entirely on paging**

## Control registers at reset

information can be found in the intel manual (11-2 Vol. 3A)

- Control registers CR2, CR3 and CR4 are all 0
- CR0 is 6000_0010h (since the pentium)
	- PE : Protection enabled bit 0 is zero (protected mode is not enabled so we are in real mode)
	- PG : bit 31 paging is also disabled
	- ET : Bit 4 is set to 1 its an Extension type originally indicates support for "Intel 387 DX math co-processor instructions" now just always hardcoded to 1.
	- CD : cache disable is set to 1 and prevents fetching from cache (helps avoid grabbing the wrong data across resets)
	- NW : Not write through is set to 1 writes to cache dont forward to RAM (which is good because RAM access hasn't been configured yet)

![](../../Files/Attachments/Pasted%20image%2020260204055244.png)

![](../../Files/Attachments/Pasted%20image%2020260204055403.png)

It looks like it reads from the cache at startup so an attacker can modify the cache and so it reads from it but no its not possible:
![](../../Files/Attachments/Pasted%20image%2020260204055631.png)
### Note
don't assume that Virtual machines behave like real ones, it has been attacks like this in the past that someone has been abbe to write into a virtual BIOS and that change will persist across VM reboots. because the OS didn't clear it.
