## MOV

mov can move :
- register to register
- memory to register, vice versa
- immediate to register or memory (an immediate can only be the source)
but never from memory to memory, note that the memory addresses are given in r/mX form.

## MOVZX, MOVSX, MOVSXD, MOVSD and MOVSW

Move with zero extend and move with sign extend are used to small value from smaller types into larger registers holding larger types.

Zero extend means the CPU unconditionally fills the high order bits of the larger register with zeros (from small to big register), Sign extend means the CPU fills the high order bits of the destination larger register with whatever the sign is set to on the small value.

MOVSX is used for signed value where are MOVZX is used for unsigned value this is because if a value is negative it has to remain negative and vice versa. check [Binary and hex](../../Programming/Encodings/Binary%20and%20hex.md) 

Move with sign extend MOVSX only sign extends from 8- or 16-bit values. MOVSXD is used to move d word values to 64bits looking at the side extension if its 1 it will put ones (treated as a negative value) if its 0 it will fill with zeros

### MOVSXD - Move with sign extend

- MOVSX technically only sign extends from 8 or 16 bit values
- If you want to sign extend a 32 bit value to 64 bits, you need to use MOVSXD
  - There's no "MOVZXD", it's always just MOVZX

### MOVZX/MOVSX - examples

- `mov eax, 0xF00DFACE`
- `mov ebx, eax` (there is no `movzx rbx, eax`: writing a 32-bit register automatically zeroes the upper 32 bits)
  - `rbx = 0x00000000`F00DFACE`
- `movsxd rbx, eax`
  - `rbx = 0xFFFFFFFF`F00DFACE`
  - Because the sign bit (most significant bit) of 0xF00DFACE is 1
### MOVSD

##### 1- Move String Double-word (legacy string instruction)

```asm
movsd   ; no operands
```

Part of the x86 string instruction family (`MOVS`, `MOVSB`, `MOVSW`, `MOVSD`, `MOVSQ`).

What it does:

- Copies a **4-byte (dword)** value from `[RSI]` to `[RDI]`
- Then automatically increments (or decrements) both `RSI` and `RDI` by 4, depending on the **Direction Flag (DF)**:
    - `DF=0` (via `CLD`) → pointers advance forward (+4)
    - `DF=1` (via `STD`) → pointers move backward (-4)

Often used with `REP` to copy chunks of memory (basically a hand-rolled `memcpy`):

```asm
cld
mov  rsi, src       ; source pointer
mov  rdi, dst       ; destination pointer
mov  rcx, count     ; number of dwords to copy
rep movsd           ; copy rcx * 4 bytes
```

##### 2- Move Scalar Double-Precision Float (SSE2)

```asm
movsd xmm0, [rax]       ; load 64-bit float from memory into xmm0
movsd [rax], xmm1       ; store 64-bit float to memory
movsd xmm0, xmm1        ; copy lower 64 bits between XMM registers
```

What it does:

- Operates on a **single `double` (64-bit IEEE 754)** value — the _scalar_ (low 64 bits) of an XMM register
- When the source is **memory → reg**: loads 64 bits, **zeroes the upper 64 bits** of the XMM register
- When the source is **reg → reg**: copies low 64 bits, **preserves the upper 64 bits** of the destination
- When the source is **reg → memory**: stores only the low 64 bits

This is what the compiler emits for `double` arithmetic:

```asm
movsd  xmm0, [rbp-8]    ; load a double
addsd  xmm0, xmm1       ; add another double
movsd  [rbp-16], xmm0   ; store result
```

### MOVSW - Move String Word

`MOVSW` is the **word (16-bit)** variant of the string move family. Copies a **2-byte (word)** value from `[RSI]` to `[RDI]`, then adjusts both pointers by **±2** based on the Direction Flag:

```asm
cld         ; DF=0, move forward
movsw       ; copy word at [RSI] → [RDI], RSI += 2, RDI += 2
```

##### Typical usage with `REP`

```asm
cld
mov  rsi, src
mov  rdi, dst
mov  rcx, count     ; number of words to copy
rep movsw           ; copies rcx * 2 bytes total
```

##### The full string move family

| Instruction | Size copied     | Pointer adjustment |
| ----------- | --------------- | ------------------ |
| `MOVSB`     | 1 byte          | ±1                 |
| `MOVSW`     | 2 bytes (word)  | ±2                 |
| `MOVSD`     | 4 bytes (dword) | ±4                 |
| `MOVSQ`     | 8 bytes (qword) | ±8                 |
