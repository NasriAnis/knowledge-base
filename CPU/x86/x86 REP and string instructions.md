## REP prefixes

| Prefix            | Full name                       | Repeats while...            |
| ----------------- | ------------------------------- | --------------------------- |
| `REP`             | Repeat                          | `ECX != 0`                  |
| `REPE` / `REPZ`   | Repeat while Equal/Zero         | `ECX != 0` **and** `ZF = 1` |
| `REPNE` / `REPNZ` | Repeat while Not Equal/Not Zero | `ECX != 0` **and** `ZF = 0` |

`REPE` and `REPZ` are the same opcode, just two mnemonics. Same for `REPNE`/`REPNZ`.

## STOS, MOVS and SCAS

### REP STOS
Repeat store string. Shows up when we add a value to an array.

- `STOS` is one of number of instructions that can have the "rep" prefix added to it, which repeat a single instruction multiple times.
- All rep operations use `cx` register as a "counter" to determine how many times to loop through the instruction. Each time it executes, it decrements `cx` by 1. Once `cx == 0`, it continues to the next instruction.
- Either stores 1, 2, 4, or 8 bytes at a time
- Either fill 1 byte at `di` with `al` or fill 1/2/4/8 bytes at `di` with `al/ax`

- Increments the `di` register by 1/2/4/8 bytes at a time, so that the repeated store operation is storing into consecutive locations.
- So there are 3 pieces which must happen before the actual rep `stos` occurs:
  - Set `di` to the start destination,
  - Set `ax/al` to the value to store,
  - Set `cx` to the number of times to store

### REP MOVS
Repeat Move Data String to String basically a `memcpy` to himself (copies from a source to a destination).

- `MOVS` is one of number of instructions that can have the "rep" prefix added to it, which repeat a single instruction multiple times.
  - `MOVS` is actually its own instruction which can be called without the REP *instruction prefix*
- All rep operations use `cx` register as a "counter" to determine how many times to loop through the instruction. Each time it executes, it decrements `cx`. Once `cx == 0`, it continues to the next instruction
- REP `MOVS` stores 1, 2, 4, or 8 bytes at a time
- Either fill 1 byte from `si` to `di` with or fill 1/2/4/8 bytes at a time from `si` to `di`
- Moves the `di` and `si` registers forward 1/2/4/8 at a time, so that the repeated store operation is storing into consecutive locations.
- So there are 3 pieces which must happen before the actual rep `movs` occurs:
  - Set `si` to the start source
  - Set `di` to the start destination
  - Set `cx` to the number of times to store

### Scan String SCAS and Store String STOS

Similar to MOVS, these instructions can operate at 1-, 2-, or 4-byte granularity. SCAS implicitly compares AL/AX/EAX with data starting at the memory address EDI; EDI is automatically incremented/decremented depending on the DF bit in EFLAGS. Given its semantic, SCAS is com-monly used along with the REP prefix to find a byte, word, or double-word in a buffer. For example, the C strlen() function can be implemented.

`SCAS` compares the value in `AL`/`AX`/`EAX`/`RAX` against a memory operand pointed to by `ES:DI` (or `RDI` in 64-bit), then advances the pointer. It sets flags but **does not store a result** — it's purely for scanning.

|Mnemonic|Compares|Register|
|---|---|---|
|`SCASB`|byte|`AL` vs `[RDI]`|
|`SCASW`|word|`AX` vs `[RDI]`|
|`SCASD`|dword|`EAX` vs `[RDI]`|
|`SCASQ`|qword|`RAX` vs `[RDI]`|

`STOS` stores the value in `AL`/`AX`/`EAX`/`RAX` into memory at `[RDI]`, then advances `RDI`. It's the **write counterpart to SCAS** — instead of comparing, it just writes.

| Mnemonic | Stores | Register        |
| -------- | ------ | --------------- |
| `STOSB`  | byte   | `AL` → `[RDI]`  |
| `STOSW`  | word   | `AX` → `[RDI]`  |
| `STOSD`  | dword  | `EAX` → `[RDI]` |
| `STOSQ`  | qword  | `RAX` → `[RDI]` |
##### Difference between other instructions

|Instruction|Direction|Flags?|Purpose|
|---|---|---|---|
|`STOS`|write to `[RDI]`|✗|fill memory|
|`SCAS`|read from `[RDI]`, compare|✓|scan memory|
|`LODS`|read from `[RSI]` into `AL`|✗|load from memory|
|`MOVS`|copy `[RSI]` → `[RDI]`|✗|`memcpy`|

## LOOP

The LOOP instruction executes a block of code ECX times. For example:

```assembly
	mov ecx, edx

loc_CFB8F:
	lodsd
	not eax
	stosd
	loop loc_CFB8F
```
