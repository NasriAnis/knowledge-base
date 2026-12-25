Move data between memory and registers in RISC-V.

Unlike most assembly instructions, stores are read from left to right: the source register comes first. Parentheses in the disassembly mean the value is used as a memory address. A word is 32 bits, a half word 16 bits and a double word 64 bits.

## Loads
The address is always `rs1 + (sign extended)imm12`.

| Instruction | Loads | Extended to the full register with |
|---|---|---|
| `lb rd, imm12(rs1)` | byte | sign |
| `lbu rd, imm12(rs1)` | byte | zeros |
| `lh rd, imm12(rs1)` | half word | sign |
| `lhu rd, imm12(rs1)` | half word | zeros |
| `lw rd, imm12(rs1)` | word | sign (on RV64) |
| `lwu rd, imm12(rs1)` | word (RV64) | zeros |
| `ld rd, imm12(rs1)` | double word (RV64) | not needed |

## Stores
| Instruction | Writes to `rs1 + (sign extended)imm12` |
|---|---|
| `sb rs2, imm12(rs1)` | bottom byte of `rs2` |
| `sh rs2, imm12(rs1)` | bottom half word of `rs2` |
| `sw rs2, imm12(rs1)` | bottom word of `rs2` |
| `sd rs2, imm12(rs1)` | all 64 bits of `rs2` (RV64) |

## Compressed forms (RV64)
The offset is **zero** extended and scaled by 8, so the bottom 3 bits are implicit zeros. Just read them like `ld` and `sd`.

| Instruction | Effect | Notes |
|---|---|---|
| `c.ld rd', uimm8(rs1')` | `rd'` = double word at `rs1' + uimm8` | registers only `x8`-`x15` |
| `c.ldsp rd, uimm9(sp)` | `rd` = double word at `sp + uimm9` | |
| `c.sdsp rs2, uimm9(sp)` | double word at `sp + uimm9` = `rs2` | only 6 bits of the immediate are stored |
