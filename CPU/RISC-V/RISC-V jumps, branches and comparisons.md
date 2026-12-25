Control flow in RISC-V: function calls, conditional branches and set-if-less-than.

## Jumps
| Instruction | Effect | Notes |
|---|---|---|
| `jal rd, imm21` | `rd = pc + 4`, then `pc = pc + (sign extended)imm21` | always pc relative; can jump back or forward about 1 MB (2^20 bytes) |
| `jalr rd, rs, imm12` | `rd = pc + 4`, then `pc = rs + (sign extended)imm12` | can jump to an address held in a register |
| `j offset` | `jal x0, offset` | jump without linking |
| `jr rs` | `jalr x0, rs, 0` | `pc = rs`; compressed form `c.jr rs` |
| `ret` | `jalr x0, ra, 0` | `pc = ra`; usually `c.jr ra` |
| `call function` | `auipc` + `jalr` | seen instead of `jal` when the target may be far |

- `rd` receives the address after the jump, so the code can return there later with `ret`. With `x0` it is thrown away.
- The least significant bit of the target is set to 0 so it doesn't get misaligned: instructions start at a multiple of 2 (compressed) or 4.

## Branches
If the condition is true then `pc = pc + offset` (signed imm13, scaled by two), else `pc = pc + 4`. Disassemblers usually show the absolute target address, not the offset.

| Instruction | Branch if |
|---|---|
| `beq rs1, rs2, offset` | equal |
| `bne rs1, rs2, offset` | not equal |
| `blt rs1, rs2, offset` | `rs1 < rs2`, signed |
| `bge rs1, rs2, offset` | `rs1 >= rs2`, signed |
| `bltu rs1, rs2, offset` | `rs1 < rs2`, unsigned |
| `bgeu rs1, rs2, offset` | `rs1 >= rs2`, unsigned |

| Pseudo instruction | Branch if | Really is |
|---|---|---|
| `beqz rs, offset` | `rs == 0` | `beq rs, x0, offset` |
| `bnez rs, offset` | `rs != 0` | `bne rs, x0, offset` |
| `bgtz rs, offset` | `rs > 0` | `blt x0, rs, offset` |
| `bltz rs, offset` | `rs < 0` | `blt rs, x0, offset` |

## Set if less than
These set `rd` to 1 if the condition is true, else to 0.

| Instruction | Condition |
|---|---|
| `slt rd, rs1, rs2` | `rs1 < rs2`, signed |
| `slti rd, rs, imm12` | `rs < imm12`, signed |
| `sltu rd, rs1, rs2` | `rs1 < rs2`, unsigned |
| `sltiu rd, rs, imm12` | `rs < imm12`, unsigned (the immediate is sign extended first) |
| `sgtz rd, rs` | `rs > 0`, pseudo of `slt rd, x0, rs` |
| `snez rd, rs` | `rs != 0`, pseudo of `sltu rd, x0, rs` |

## Images
### slt
![Pasted image 20251221192934](../../Files/Attachments/Pasted%20image%2020251221192934.png)
### slti, sltiu
![Pasted image 20251221192929](../../Files/Attachments/Pasted%20image%2020251221192929.png)
![Pasted image 20251221192923](../../Files/Attachments/Pasted%20image%2020251221192923.png)
### sltu
![Pasted image 20251221192941](../../Files/Attachments/Pasted%20image%2020251221192941.png)

[OST2 lesson on sltu](https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch1005_IntroRISCV+2024_v1/block-v1:OpenSecurityTraining2+Arch1005_IntroRISCV+2024_v1+type@sequential+block@fac4ee1079304c2eb2c936e61c8998fb/block-v1:OpenSecurityTraining2+Arch1005_IntroRISCV+2024_v1+type@vertical+block@175093ed381a41f6a38be1e61e09a059)
