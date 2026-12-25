## 32-bit x86 Register Roles (common conventions)

#### **General-purpose registers**

|Register|Typical Role|
|---|---|
|**EAX**|Return value, accumulator|
|**EBX**|Callee-saved general register|
|**ECX**|Counter for loops (`rep` instructions)|
|**EDX**|Extension of EAX for 64-bit math, I/O port operations|
|**ESI**|Source index (string/array ops), callee-saved|
|**EDI**|Destination index (string/array ops), callee-saved|
|**EBP**|Frame/base pointer|
|**ESP**|Stack pointer|

#### **Special registers**

- **EIP** → instruction pointer
- **EFLAGS** → flags
- **Segment registers** → CS, DS, SS, etc.

---

## 64-bit x86-64 Register Roles (System V / Linux)

#### **Function arguments**

| Register | Argument |
| -------- | -------- |
| **RDI**  | arg1     |
| **RSI**  | arg2     |
| **RDX**  | arg3     |
| **RCX**  | arg4     |
| **R8**   | arg5     |
| **R9**   | arg6     |

#### **Return value**

- **RAX** → main return value
- **RDX:RAX** → for 128-bit returns

#### **Callee-saved registers** (must be preserved by the function)

- RBX
- RBP
- R12–R15
- (and RSP always preserved)

#### **Caller-saved registers**

- RAX, RCX, RDX, RSI, RDI, R8–R11

## Caller saved and callee saved

- Caller saved (volatile) : 
	- in this case the caller function is responsible for saving these before a call (volatile registers after a call)
	- Some of the registers on x86-64 system V ABI: `rax`, `rcx`, `rdx`, `rsi`, `rdi`, `r8`–`r11`

- Callee saved (None volatile / saved) :
	- The called function is responsible for preserving it
	- Some of the registers on x86-64 System V ABI — `rbx`, `rbp`, `r12`–`r15`.

```
Higher addresses
┌─────────────────────┐
│ caller's locals /    │
│ caller's frame       │
├─────────────────────┤
│ caller-saved regs    │  ← pushed by the CALLER, right before `call`,
│ (if caller pushed    │     only if it needs them preserved
│  any, before calling)│
├─────────────────────┤
│ return address        │  ← pushed automatically by `call`
├─────────────────────┤
│ saved rbp (old base)  │  ← callee-saved, pushed in callee's prologue
├─────────────────────┤
│ other callee-saved    │  ← rbx, r12-r15, if the callee uses them
│ regs the callee uses  │
├─────────────────────┤
│ callee's locals       │
└─────────────────────┘
Lower addresses
```

## 32-bit and 64-bit conventions

A **calling convention** is simply _the rules that define how functions are called_:
- How arguments are passed (registers or stack)
- Who cleans the stack (caller or callee)
- Where the return value is stored
- How registers must be preserved (“saved”)
### 32bit calling convention
##### **1. stdcall**
Used by Windows API (32-bit).
- **Arguments:** pushed on **stack**, right-to-left
- **Stack cleanup:** callee (`ret 0x10` for example)
- **Return value:** `EAX`
- **Preserved registers:** `EBX`, `ESI`, `EDI`, `EBP`

##### **2. cdecl**
Used by most C programs.
- **Arguments:** stack, right-to-left
- **Stack cleanup:** caller (`add esp, X`)
- **Return value:** `EAX`

##### **3. fastcall**
Used to make calls faster.
- **Arguments:** first 2 arguments in registers
    - Microsoft fastcall → `ECX`, then `EDX`
    - GCC fastcall → same registers
- Rest go on the stack
- **Stack cleanup:** callee
- **Return:** `EAX`

cdecl example (the caller cleans the stack):
```
push 5
push 2
call func
add esp, 8
```
### **64-bit Calling Conventions (x86-64)**

Here things change a LOT.  
Most parameters are passed in **registers**, not the stack.

#### **1. Windows x64 Calling Convention**
(Used by ALL 64-bit Windows code.)
- **Arguments:**
    - RCX = 1st
    - RDX = 2nd
    - R8 = 3rd
    - R9 = 4th
    - Others → stack
- **Return value:** RAX
- **Shadow space:** Caller reserves **32 bytes** before calling  
    (Windows-specific)
- **Preserved registers:**
    - RBX, RBP, RDI, RSI
    - R12, R13, R14, R15  
        (callee must restore them)

Example:
```
mov rcx, 10     ; arg1 
mov rdx, 20     ; arg2 
call func
```
#### **2. System V AMD64 Calling Convention**
Used on **Linux, macOS**, BSD etc.
- **Arguments:**
    - RDI
    - RSI
    - RDX
    - RCX
    - R8
    - R9
    - (same order for integer args)
- **Return value:** RAX
- **Preserved registers:**
    - RBX, RBP, R12–R15

Example:
```
mov rdi, 10 
mov rsi, 20 
call func
```
### Differences Between 32-bit and 64-bit Calling Conventions

| Feature           | 32-bit x86            | 64-bit x86-64           |
| ----------------- | --------------------- | ----------------------- |
| **Arguments**     | Mainly on **stack**   | Mostly in **registers** |
| **Return value**  | EAX                   | RAX                     |
| **Stack cleanup** | Depends on convention | Always caller           |
| **Shadow space**  | No                    | Windows only            |
| **Registers**     | 8 general-purpose     | 16 general-purpose      |
| **Pointer size**  | 4 bytes               | 8 bytes                 |

### notes
- visual studio puts the first argument to a function in rcx
- eax or rax is the place where the return value returns from a c function

## Windows x64 shadow space

**Shadow store = mandatory 32 bytes reserved by the caller before every call in Windows x64.**  
It acts as a home area for the 4 register-passed arguments (RCX, RDX, R8, R9).  
Functions can spill arguments there or read them after setting up a frame.  
It is required even if the function takes no arguments.
##### Shadow store location 
```
[RSP + 0x00] ← (unused, reserved for RCX)
[RSP + 0x08] ← (reserved for RDX)
[RSP + 0x10] ← (reserved for R8)
[RSP + 0x18] ← (reserved for R9)
```
This is how the caller sees it just before `call`. In the callee, `[RSP]` holds the return address, so everything is 8 bytes further: RCX home = `[RSP + 0x08]`, RDX = `[RSP + 0x10]`, R8 = `[RSP + 0x18]`, R9 = `[RSP + 0x20]`.
##### Caller allocation 
```
sub     rsp, 20h      ; 32 bytes shadow space
call    Function
add     rsp, 20h
```
Even if the function takes **0 arguments**, these 32 bytes MUST exist

If the function wants to save its arguments:
```
mov [rsp + 8], rcx     ; save 1st argument
mov [rsp + 10h], rdx   ; save 2nd argument
```

If the function sets up a frame:
```
push rbp 
mov  rbp, rsp 
sub  rsp, <locals>
```

Then the shadow space moves relative to RBP:

```
[rbp + 10h] = RCX home 
[rbp + 18h] = RDX home 
[rbp + 20h] = R8  home 
[rbp + 28h] = R9  home
```
### Difference between callee and caller
The caller is the function that _initiates_ the call.
##### The caller’s responsibilities:
✔ Prepare arguments (in registers or on the stack)  
✔ Allocate shadow space (Windows x64 only)  
✔ Preserve some registers (depending on calling convention)  
✔ Execute the `call` instruction  
✔ Clean up the stack after the call (Windows x64)

---

The **callee** is the function that _is being called_. 
##### The callee’s responsibilities:
✔ Create a stack frame (optional but common)  
✔ Save registers it will modify (callee-saved registers: RBX, RBP, RDI, RSI, R12–R15 on x64)  
✔ Perform its work  
✔ Restore saved registers  
✔ Return with `ret`

## Linux and Windows ABI in detail

### System V AMD64 ABI (Linux, macOS, BSDs)

This is the ABI you'll encounter in every ELF binary on Linux.

**Integer/pointer argument order:**

`RDI → RSI → RDX → RCX → R8 → R9 → stack`

The first six integer or pointer arguments go into registers, left to right. The seventh and beyond are pushed onto the stack in reverse order (right to left), so the seventh argument is at `[RSP+8]` in the callee's frame.

**Floating-point arguments** use `XMM0–XMM7`, independently of the integer registers. So a function like `foo(int a, double b, int c)` puts `a` in `RDI`, `b` in `XMM0`, and `c` in `RSI`.

**Return values:** Integers and pointers come back in `RAX`. Values larger than a register (like a 128-bit integer) spill into `RDX:RAX`. Floats come back in `XMM0`.

**Caller-saved (volatile) registers:** `RAX, RCX, RDX, RSI, RDI, R8, R9, R10, R11`, plus `XMM0–XMM15`. The callee is free to clobber these — the caller must save them if it needs them after the call.

**Callee-saved (non-volatile) registers:** `RBX, RBP, R12, R13, R14, R15`. If a function uses any of these, it must push them at entry and pop them before returning. This is how you spot a heavy function in Ghidra — lots of pushes of R12–R15 at the top.

**Stack alignment:** The stack must be 16-byte aligned _at the point of the `call` instruction_. Because `call` pushes an 8-byte return address, `RSP` inside the callee is always 8 bytes off from 16-byte alignment on entry. So if a function needs SSE/AVX stack operations, it has to do `sub rsp, 8` (or any amount that makes the total a multiple of 16) before those operations. You'll see compilers emit `sub rsp, N` at the top of functions partly for locals, partly to maintain this alignment.

**The red zone:** In the SysV ABI, the 128 bytes _below_ `RSP` are guaranteed not to be disturbed by signal handlers. Leaf functions (functions that don't call anything else) can use this area as a scratch space without adjusting `RSP` at all. This is why you'll sometimes see leaf functions access `[rsp-8]`, `[rsp-16]` etc. without ever doing a `sub rsp`. The red zone doesn't exist on Windows.

---

### Windows x64 ABI

Microsoft designed their own x64 convention and it's quite different.

**Integer/pointer argument order:**

`RCX → RDX → R8 → R9 → stack`

Only four register arguments. The fifth and beyond go on the stack. Crucially, the mapping is _positional_, not type-separated — if the first argument is a float, it goes in `XMM0` and `RCX` is skipped. A function `foo(int a, double b, int c, double d)` puts `a` in `RCX`, `b` in `XMM1`, `c` in `R8`, `d` in `XMM3`.

**Shadow space (home space):** The caller must allocate 32 bytes on the stack before every call, even if the callee takes zero arguments. These 32 bytes — 8 bytes for each of the four parameter registers — are reserved for the callee to spill its register arguments to if it wants. Many functions don't use it, but the space must be there. This is why Windows stack frames look "taller" than Linux ones in disassembly.

**Return values:** Same as SysV — `RAX` for integers, `XMM0` for floats. Large structs: if the return type doesn't fit in a register, the caller allocates space and passes its address in `RCX` as an implicit first argument (shifting the real first argument to `RDX`).

**Caller-saved (volatile):** `RAX, RCX, RDX, R8, R9, R10, R11`, plus `XMM0–XMM5`.

**Callee-saved (non-volatile):** `RBX, RBP, RDI, RSI, R12, R13, R14, R15`, plus `XMM6–XMM15`. Notice that `RDI` and `RSI` are callee-saved on Windows — the opposite of Linux where they're argument registers (and thus volatile). This trips up a lot of people porting shellcode.

**Stack alignment:** Same 16-byte rule, same 8-byte offset on entry. No red zone — Windows uses the full stack for signal/exception dispatch.

**Structured Exception Handling (SEH):** Windows x64 uses table-based SEH. Exception metadata (`.pdata` and `.xdata` sections) maps every function's prolog/epilog instructions and unwind operations. This means the OS can unwind the stack without executing any code, which has significant implications for RE: you can reconstruct frame layouts by reading these tables even from a stripped binary.

### Stack frame layout comparison

Here's what the stack looks like just after a non-leaf function sets up its frame on each platform:
![](../../Files/Attachments/Pasted%20image%2020260331085500.png)

### Key differences at a glance

| Property              | Linux / SysV AMD64        | Windows x64                         |
| --------------------- | ------------------------- | ----------------------------------- |
| Integer arg registers | RDI RSI RDX RCX R8 R9     | RCX RDX R8 R9                       |
| Float arg registers   | XMM0–XMM7 (parallel)      | XMM0–XMM3 (positional)              |
| Stack args start at   | arg 7                     | arg 5                               |
| Shadow space          | none                      | 32 bytes always                     |
| Callee-saved          | RBX RBP R12–R15           | RBX RBP RDI RSI R12–R15 XMM6–XMM15  |
| Red zone              | 128 bytes below RSP       | none                                |
| Exception model       | DWARF `.eh_frame`         | Table-based SEH (`.pdata`/`.xdata`) |
| Return int            | RAX (RDX:RAX for 128-bit) | RAX                                 |
| Return float          | XMM0                      | XMM0                                |

### Practical RE heuristics

**Spotting argument count:** Count how many of `RDI/RSI/RDX/RCX/R8/R9` are written before a call on Linux, or `RCX/RDX/R8/R9` on Windows. Each one written = one integer argument. Any `XMM` register loaded = one float arg. This is faster than reading every call's context.

**Finding the real first argument on Windows:** If a function takes a struct return value, `RCX` holds a hidden pointer and the first "real" argument shifts to `RDX`. Watch for functions where `RCX` is never read as an integer but is always stored somewhere — that's the pattern.

**Red zone exploitation on Linux:** Leaf functions in Linux binaries may use memory below `RSP` without adjusting the stack pointer. If you see `mov [rsp-0x10], rax` without a preceding `sub rsp`, that's intentional — not a disassembler error.

**SEH in Windows RE:** In x64 Windows binaries, every function with an exception handler has a corresponding entry in `.pdata`. IDA and Ghidra parse these automatically, which helps recover function boundaries even in stripped binaries. If a function appears to start at an odd address, check if `.pdata` disagrees — the table is ground truth.

**Identifying Windows binaries by shadow space:** If you see `sub rsp, 0x28` (40 = 32 shadow + 8 alignment) or `sub rsp, 0x48` patterns at function entry, you're almost certainly in a Windows binary. Linux prologues tend to have more irregular sub values because they don't have the fixed 32-byte overhead.
