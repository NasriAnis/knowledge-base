### 1. Condition Code Suffixes (A32/T32 only)

Appended to most instructions to make them conditionally execute based on CPSR flags:

|Suffix|Meaning|Flags|
|---|---|---|
|`EQ`|Equal|Z=1|
|`NE`|Not Equal|Z=0|
|`CS` / `HS`|Carry Set / Unsigned Higher or Same|C=1|
|`CC` / `LO`|Carry Clear / Unsigned Lower|C=0|
|`MI`|Minus / Negative|N=1|
|`PL`|Plus / Positive or Zero|N=0|
|`VS`|Overflow Set|V=1|
|`VC`|Overflow Clear|V=0|
|`HI`|Unsigned Higher|C=1 and Z=0|
|`LS`|Unsigned Lower or Same|C=0 or Z=1|
|`GE`|Signed Greater or Equal|N=V|
|`LT`|Signed Less Than|N≠V|
|`GT`|Signed Greater Than|Z=0 and N=V|
|`LE`|Signed Less or Equal|Z=1 or N≠V|
|`AL`|Always (default, usually omitted)|—|

> In **AArch64 (A64)**, condition codes are only used on `B.cond`, `CSEL`, `CSET`, etc. — not freely appended to all instructions.

---

### 2. `S` Suffix — Update Flags

- `S` causes the instruction to update the **CPSR/NZCV** flags.
- Example: `ADDS`, `SUBS`, `MOVS`, `ANDS`
- In A64, many instructions like `ADDS`, `SUBS` exist as separate mnemonics rather than a suffix variant.

---

### 3. Width / Size Suffixes

Used on load/store and data processing instructions:

|Suffix|Meaning|
|---|---|
|`B`|Byte (8-bit)|
|`H`|Halfword (16-bit)|
|`W`|Word (32-bit)|
|`D`|Doubleword (64-bit)|
|`Q`|Quadword (128-bit, NEON/SVE)|

Examples: `LDRB`, `LDRH`, `LDRD`, `STR` (word implied)

---

### 4. Sign Extension Suffixes (Load)

|Suffix|Meaning|
|---|---|
|`SB`|Signed Byte (sign-extend to 32/64-bit)|
|`SH`|Signed Halfword|
|`SW`|Signed Word (A64 only, `LDRSW`)|

Examples: `LDRSB`, `LDRSH`, `LDRSW`

---

### 5. Addressing Mode Suffixes (A32/T32)

Appended to load/store to indicate the indexing mode:

|Suffix|Meaning|
|---|---|
|(none)|Offset addressing|
|`!`|Pre-indexed (writeback) — not a letter suffix but a modifier|

For block transfers (`LDM`/`STM`):

|Suffix|Meaning|
|---|---|
|`IA`|Increment After|
|`IB`|Increment Before|
|`DA`|Decrement After|
|`DB`|Decrement Before|
|`FD`|Full Descending (stack alias)|
|`FA`|Full Ascending|
|`ED`|Empty Descending|
|`EA`|Empty Ascending|

---

### 6. Shift / Rotate Suffixes (as inline operand modifiers)

Used within operands, not on the mnemonic itself, but part of the ISA syntax:

|Suffix|Meaning|
|---|---|
|`LSL`|Logical Shift Left|
|`LSR`|Logical Shift Right|
|`ASR`|Arithmetic Shift Right|
|`ROR`|Rotate Right|
|`RRX`|Rotate Right with Extend (A32 only)|

---

### 7. SIMD/NEON/FP Type Suffixes

Used on Advanced SIMD and floating-point instructions to denote element type:

|Suffix|Meaning|
|---|---|
|`.8` / `B`|8-bit integer elements|
|`.16` / `H`|16-bit integer / half-precision FP|
|`.32` / `S`|32-bit integer / single-precision FP|
|`.64` / `D`|64-bit integer / double-precision FP|
|`.128` / `Q`|128-bit (quad register)|
|`I8..I64`|Signed integer of given width|
|`U8..U64`|Unsigned integer of given width|
|`F16/F32/F64`|Floating point|
|`P8/P16`|Polynomial|

In **A64 NEON**, register suffixes like `V0.4S`, `V1.8B`, `V2.2D` encode lane count and element size directly.

---

### 8. SVE (Scalable Vector Extension) Suffixes

|Suffix|Meaning|
|---|---|
|`/Z`|Zeroing predicate (inactive lanes → 0)|
|`/M`|Merging predicate (inactive lanes kept)|

---

### 9. Thumb / Thumb-2 Specific

|Suffix|Meaning|
|---|---|
|`.N`|Force **Narrow** (16-bit Thumb encoding)|
|`.W`|Force **Wide** (32-bit Thumb-2 encoding)|

---

### 10. Barrier / Ordering Suffixes

Used with `DMB`, `DSB`, `ISB`:

|Suffix|Meaning|
|---|---|
|`SY`|Full system barrier|
|`ST`|Stores only|
|`LD`|Loads only|
|`ISH`|Inner Shareable|
|`ISHST`|Inner Shareable, stores|
|`ISHLD`|Inner Shareable, loads|
|`OSH`|Outer Shareable|
|`NSH`|Non-Shareable|

---

### 11. Atomics Suffixes (A64, ARMv8.1+)

Load/store exclusive and atomic instructions use ordering suffixes:

|Suffix|Meaning|
|---|---|
|`A`|Acquire semantics|
|`L`|Release semantics|
|`AL`|Acquire + Release|

Examples: `LDAR`, `STLR`, `LDAXR`, `STLXR`, `LDADD`, `STADD`
