### Local Variables — `[rbp - offset]` or `[rsp + offset]`

Local variables live on the **stack**, allocated by the function prologue.

```nasm
push rbp
mov  rbp, rsp
sub  rsp, 0x20        ; allocates 32 bytes for locals

mov  [rbp - 0x4],  eax   ; local int  (4 bytes)
mov  [rbp - 0x10], rax   ; local ptr or int64
```

**Signs it's a local:**

- Negative offset from `rbp` → almost always a local variable
- Positive offset from `rsp` → also locals (in leaf functions or after omitting frame pointer)
- Ghidra/IDA will name them `local_4`, `local_10`, etc.

---

### Function Parameters — `[rbp + offset]` or registers

**x86-64 Linux (System V ABI)** — first 6 args in registers:

|Arg|Register|
|---|---|
|1st|`rdi`|
|2nd|`rsi`|
|3rd|`rdx`|
|4th|`rcx`|
|5th|`r8`|
|6th|`r9`|
|7+|`[rbp + 0x10]`, `[rbp + 0x18]`, ...|

```nasm
; int foo(int a, int b)
; a = edi, b = esi
mov [rbp - 0x4], edi    ; compiler spills param to stack
mov [rbp - 0x8], esi
```

**Signs it's a parameter:**

- Register usage at the very start of a function before any computation
- Positive `rbp` offsets beyond the saved return address (64-bit: `+0x8` is the return address and stack args start at `+0x10`; 32-bit: `+0x4` and `+0x8`)
- IDA names them `arg_0`, `arg_4`, etc.


**In 32-bit (cdecl/stdcall)**, the caller pushes params onto the stack before the call, so they genuinely live above RBP:

```nasm
; 32-bit: params were pushed by caller → they're above EBP
mov eax, [ebp + 0x8]    ; param a — actually on the stack
mov ecx, [ebp + 0xC]    ; param b — actually on the stack
```
##### Exception 1 — `EBP+4` is the return address

```
[EBP + 0x00]  →  saved EBP (from push ebp)
[EBP + 0x04]  →  return address  ← not a parameter
[EBP + 0x08]  →  1st parameter
[EBP + 0x0C]  →  2nd parameter
[EBP + 0x10]  →  3rd parameter
```

So parameters only start at `EBP+8`, not `EBP+4`.

##### Exception 2 — saved registers

If the function pushes registers to preserve them (common in x86):

```nasm
push ebp
mov  ebp, esp
push ebx          ; saved register — now at [EBP-4]
push esi          ; saved register — now at [EBP-8]
push edi          ; saved register — now at [EBP-C]
sub  esp, 0x10    ; room for locals
```

These are negative so still fine — but worth knowing they're not locals either.

##### Exception 3 — no frame pointer (`-fomit-frame-pointer`)

Modern compilers often **omit EBP as a frame pointer entirely** and use it as a general register. In this case:

- There's no `push ebp / mov ebp, esp` prologue
- Everything is accessed via `ESP + offset` instead
- `EBP` might just be a regular variable, nothing special

```nasm
; no frame pointer — everything relative to ESP
mov eax, [esp + 0x04]   ; 1st parameter
mov ecx, [esp + 0x08]   ; 2nd parameter
mov edx, [esp + 0x10]   ; local variable
```

This is very common in optimized release builds, which makes RE harder.

##### Exception 4 — 64-bit code

In x86-64, **parameters are passed in registers** (RDI, RSI, RDX, RCX, R8, R9), not on the stack. `RBP+` offsets are rare and usually just spilled parameters the compiler pushed to stack for bookkeeping, not the "real" calling convention.

---

### The reliable mental model
```
EBP + 0x00  →  saved EBP
EBP + 0x04  →  return address
EBP + 0x08  →  param 1        ← parameters start here
EBP + 0x0C  →  param 2
EBP + 0x10  →  param 3
EBP - 0x04  →  local 1        ← locals start here
EBP - 0x08  →  local 2
````

---

### Global / Static Variables — absolute or RIP-relative address

Globals live in the `.data`, `.bss`, or `.rodata` sections — **not** on the stack.

```nasm
mov eax, [0x404020]           ; 32-bit: direct absolute address
mov eax, [rip + 0x2fe0]       ; 64-bit: RIP-relative addressing
lea rax, [rip + 0x1f00]       ; taking address of a global
```

**Signs it's a global:**

- RIP-relative access (`[rip + disp]`) in 64-bit code
- Hard-coded address in 32-bit code
- Address falls in a known section (check in IDA: `Names` window, or Ghidra: `Symbol Table`)
- Survives across function calls — not tied to any stack frame

---

### Heap Variables — pointer in a register/local, dereferenced

Heap objects are accessed **indirectly** through a pointer.

```
; malloc result stored in local pointer
call malloc
mov  [rbp - 0x8], rax    ; store heap ptr as local variable

; later: access heap field
mov  rax, [rbp - 0x8]    ; load the pointer
mov  dword [rax + 0x4], 1 ; write to heap object field at offset +4
```

**Signs it's heap:**
- Pointer comes from `malloc`/`calloc`/`new` or a custom allocator
- Double indirection: load a local/global → then dereference with an offset
- Offsets like `[rax]`, `[rax+4]`, `[rax+8]` suggest struct field access on a heap object

---

### Quick Mental Model
```
[rbp - N]        →  local variable
[rbp + N]        →  parameter (spilled, or 32-bit calling conv)
rdi/rsi/rdx...   →  parameter (not yet spilled)
[rip + N]        →  global / static
[reg + N]        →  struct field or array element (could be heap or stack)
```

---

### In IDA / Ghidra

**IDA** automatically detects and labels these in the stack frame view:
- Open it with `Ctrl+K` inside a function
- Variables above `var_0` (saved RBP) = locals
- Variables below = args (in 32-bit / cdecl)
- You can press **N** to rename any variable

**Ghidra** shows them in the decompiler with auto-names like:
- `local_18` → local at offset -0x18 from frame
- `param_1`, `param_2` → function parameters
- Globals appear by their symbol name if present, or as raw addresses

---

### Practical Tip: Stack Frame Diagram

When reversing a function, the first thing to sketch mentally:
```
High addresses (32-bit example)
[ebp + 0xC]  arg 2         <- pushed by the caller
[ebp + 0x8]  arg 1         <- pushed by the caller
[ebp + 0x4]  return address <- pushed by call
[ebp + 0x0]  saved ebp     <- push ebp
[ebp - 0x4]  local 1
[ebp - 0x8]  local 2
[ebp - 0x10] local 3
Low addresses (esp points here)
````
