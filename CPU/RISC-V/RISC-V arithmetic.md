Add, subtract, build constants and extend values in RISC-V.

`imm12` is always sign extended. The `w` versions exist only on RV64: they work on the bottom 32 bits and sign extend the 32-bit result to 64 bits. Overflow is ignored.

## Add and subtract
| Instruction | Effect | Notes |
|---|---|---|
| `add rd, rs1, rs2` | `rd = rs1 + rs2` | always three operands |
| `addi rd, rs, imm12` | `rd = rs + imm12` | |
| `sub rd, rs1, rs2` | `rd = rs1 - rs2` | |
| `addw rd, rs1, rs2` | `rd = low32(rs1) + low32(rs2)` | RV64 |
| `addiw rd, rs1, imm12` | `rd = low32(rs1) + imm12` | RV64 |
| `subw rd, rs1, rs2` | `rd = low32(rs1) - low32(rs2)` | RV64 |

## Constants and addresses
| Instruction | Effect | Notes |
|---|---|---|
| `li rd, imm12` | `rd = imm12` | pseudo of `addi rd, x0, imm12`; larger values become `lui` + `addi` |
| `lui rd, Uimm20` | `rd[31:12] = Uimm20` | sets the lower 12 bits to 0. To build a 32-bit constant do `lui` then `addi`, not the inverse. |
| `auipc rd, Uimm20` | `rd = pc + (Uimm20 << 12)` | |

## Move and extend
| Instruction | Effect | Pseudo of |
|---|---|---|
| `mv rd, rs` | `rd = rs` | `addi rd, rs, 0` |
| `nop` | nothing; pads, aligns or delays | `addi x0, x0, 0` |
| `sext.w rd, rs` | bottom 32 bits of `rs`, sign extended to 64 bits | `addiw rd, rs, 0` |
| `zext.b rd, rs` | bottom 8 bits of `rs`, zero extended to 64 bits | `andi rd, rs, 255` |

## Compressed forms (16-bit instructions)
`rd'` and `rs2'` can only be `x8`-`x15` (`s0`-`s1`, `a0`-`a5`).

| Instruction | Expands to | Notes |
|---|---|---|
| `c.add rd, rs2` | `add rd, rd, rs2` | only two operands |
| `c.addi rd, nzimm6` | `addi rd, rd, nzimm6` | non-zero, sign extended 6-bit immediate |
| `c.addi4spn rd', sp, nzuimm10` | `addi rd', sp, nzuimm10` | zero extended, scaled by 4, so the bottom 2 bits are implicit zeros and only 8 bits are stored. "Non destructive": `sp` itself doesn't change. |
| `c.addi16sp sp, nzimm10` | `addi sp, sp, nzimm10` | immediate scaled by 16 |
| `c.sub rd', rs2'` | `sub rd', rd', rs2'` | |
| `c.addw rd', rs2'` | `addw rd', rd', rs2'` | RV64 |
| `c.addiw rd, imm6` | `addiw rd, rd, imm6` | RV64, `rd` not `x0` |
| `c.li rd, imm6` | `addi rd, x0, imm6` | |
| `c.lui rd, nzUimm6` | `lui rd, nzUimm6` | sets `rd[17:12]`; `rd` cannot be `x0` or `x2` |
| `c.nop` | `nop` | same encoding as `c.addi` with `x0` |

## Images
### add, c.add
![Pasted image 20251209130730](../../Files/Attachments/Pasted%20image%2020251209130730.png)
### addi, c.addi4spn, c.addi16sp
![Pasted image 20251204134629](../../Files/Attachments/Pasted%20image%2020251204134629.png)
![Pasted image 20251206072418](../../Files/Attachments/Pasted%20image%2020251206072418.png)
### auipc
![Pasted image 20251208044451](../../Files/Attachments/Pasted%20image%2020251208044451.png)
![Pasted image 20251208044508](../../Files/Attachments/Pasted%20image%2020251208044508.png)
### lui, c.lui
![Pasted image 20251210041433](../../Files/Attachments/Pasted%20image%2020251210041433.png)
