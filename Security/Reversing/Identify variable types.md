### 1. How it's accessed — size of the operand

The **register/operand size** used tells you the data type width:

|Access|Size|Likely type|
|---|---|---|
|`byte ptr [ebp-X]` or `al/bl`|1 byte|`char`, `uint8_t`, `bool`|
|`word ptr [ebp-X]` or `ax/bx`|2 bytes|`short`, `uint16_t`|
|`dword ptr [ebp-X]` or `eax`|4 bytes|`int`, `uint32_t`, `float`, pointer (32-bit)|
|`qword ptr [ebp-X]` or `rax`|8 bytes|`long long`, `double`, pointer (64-bit)|

---

### 2. What instructions operate on it

The **instructions used** on a variable hint at its type:

```nasm
; integer arithmetic → int/long
add eax, 1
imul eax, ebx

; floating point operations → float/double
fld  dword [ebp-8]     ; float
fld  qword [ebp-8]     ; double
addss xmm0, xmm1       ; float (SSE)
addsd xmm0, xmm1       ; double (SSE)

; zero-extension on load → unsigned
movzx eax, byte [ebp-4]   ; unsigned char

; sign-extension on load → signed
movsx eax, byte [ebp-4]   ; signed char

; compared against 0/1 only → bool
cmp  al, 0
test al, al
```

---

### 3. How it's passed to known functions

If a variable is passed to a **library function you recognize**, the function signature tells you the type:

```nasm
push dword [ebp - 0x8]
call strlen             ; → it's a char* (pointer to string)

push dword [ebp - 0x4]
call fopen              ; → char* filename

lea  eax, [ebp - 0x12C]
push eax
call scanf              ; → char buf[] (array on stack)
```

This is one of the **most powerful** tricks — library calls are a free type hint.

---

### 4. Struct / array pattern — repeated offset access

If you see the same base pointer accessed at **regular intervals**, it's a struct or array:

```nasm
mov eax, [ebx]         ; field at offset 0
mov ecx, [ebx + 4]     ; field at offset 4
mov edx, [ebx + 8]     ; field at offset 8
```

- **Regular spacing** (all +4, all +8) → array of same type
- **Irregular spacing** → struct with mixed types
- In Ghidra/IDA you can define a struct and apply it to the pointer, which makes the decompiler output much cleaner

---

### 5. Comparison values

What a variable is **compared against** gives semantic meaning:

```nasm
cmp eax, 0             ; null check → likely a pointer
cmp eax, 0xFF          ; max byte value → char or byte flag
cmp eax, 0x7FFFFFFF    ; INT_MAX → signed int boundary check
test eax, 1            ; checking LSB → odd/even, or flag bitmask
and eax, 0xFF          ; masking to byte → treating as char/byte
```

---

### 6. How it's initialized

```nasm
mov dword [ebp-4], 0         ; int = 0
mov dword [ebp-4], 1         ; bool or int flag
mov dword [ebp-8], 0x3F800000 ; float = 1.0f (IEEE 754 representation)
lea eax, [some_label]
mov [ebp-4], eax             ; pointer initialized to a known address
```

The value `0x3F800000` for example is an immediate tell for `float 1.0`.

---

### 7. Sign-aware operations

Signed vs unsigned is revealed by which **branch/arithmetic variant** is used:

|Signed|Unsigned|
|---|---|
|`jl` / `jg`|`jb` / `ja`|
|`imul`|`mul`|
|`idiv`|`div`|
|`sar` (arithmetic shift)|`shr` (logical shift)|
|`movsx`|`movzx`|

---

### Putting it all together

In practice you combine all of these at once. For example:

```nasm
movsx  eax, byte [ebp - 0x1]   ; signed char
cmp    eax, 0x61                ; compared to 'a' (ASCII)
jl     short loc_...
cmp    eax, 0x7A                ; compared to 'z'
jg     short loc_...
```

Just from this snippet you can deduce: **signed char, likely being checked if it's a lowercase ASCII letter** — no debug symbols needed.
