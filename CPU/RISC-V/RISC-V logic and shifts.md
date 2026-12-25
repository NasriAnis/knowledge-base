Bitwise and shift instructions in RISC-V. See [Shifting and hex digits](Shifting%20and%20hex%20digits.md) for how shifts change a hex value.

## Logic
| Instruction | Effect |
|---|---|
| `and rd, rs1, rs2` | `rd = rs1 & rs2` |
| `andi rd, rs, imm12` | `rd = rs & (sign extended)imm12` |
| `or rd, rs1, rs2` | `rd = rs1 \| rs2` |
| `ori rd, rs, imm12` | `rd = rs \| (sign extended)imm12` |
| `xor rd, rs1, rs2` | `rd = rs1 ^ rs2` |
| `xori rd, rs, imm12` | `rd = rs ^ (sign extended)imm12` |
| `not rd, rs` | pseudo of `xori rd, rs, -1` |

## Shifts
The shift amount is an immediate (`...i`) or the bottom bits of `rs2`: 5 bits on RV32, 6 bits on RV64. The `w` versions (RV64) always use 5 bits, work on the bottom 32 bits, and sign extend the 32-bit result to 64 bits.

| Instructions | Shift | Empty bits filled with |
|---|---|---|
| `sll` `slli` `sllw` `slliw` | left logical | zeros |
| `srl` `srli` `srlw` `srliw` | right logical | zeros |
| `sra` `srai` `sraw` `sraiw` | right arithmetic | copies of the sign bit |

- A left shift doesn't care whether the value is signed or not.
- Use the arithmetic right shift for signed values. Mixing up signed and unsigned shifts makes weak code (integer bugs).

## Images
### and
![Pasted image 20251217122409](../../Files/Attachments/Pasted%20image%2020251217122409.png)
### or
![Pasted image 20251217122500](../../Files/Attachments/Pasted%20image%2020251217122500.png)
### xor, not
![Pasted image 20251217122519](../../Files/Attachments/Pasted%20image%2020251217122519.png)
![Pasted image 20251217122539](../../Files/Attachments/Pasted%20image%2020251217122539.png)
### sll
![Pasted image 20251220044951](../../Files/Attachments/Pasted%20image%2020251220044951.png)
![Pasted image 20251220045018](../../Files/Attachments/Pasted%20image%2020251220045018.png)
![Pasted image 20251220045123](../../Files/Attachments/Pasted%20image%2020251220045123.png)
![Pasted image 20251220045239](../../Files/Attachments/Pasted%20image%2020251220045239.png)
### slli
![Pasted image 20251219073042](../../Files/Attachments/Pasted%20image%2020251219073042.png)
### sra, srai
![Pasted image 20251220045448](../../Files/Attachments/Pasted%20image%2020251220045448.png)
![Pasted image 20251219080100](../../Files/Attachments/Pasted%20image%2020251219080100.png)
![Pasted image 20251219080117](../../Files/Attachments/Pasted%20image%2020251219080117.png)
### srl, srli
![Pasted image 20251220045355](../../Files/Attachments/Pasted%20image%2020251220045355.png)
![Pasted image 20251219073253](../../Files/Attachments/Pasted%20image%2020251219073253.png)
### slliw
![Pasted image 20251220061311](../../Files/Attachments/Pasted%20image%2020251220061311.png)
![Pasted image 20251220061354](../../Files/Attachments/Pasted%20image%2020251220061354.png)
![Pasted image 20251220061408](../../Files/Attachments/Pasted%20image%2020251220061408.png)
### sllw
It is a word, so only the bottom 32 bits (0x55667788) are taken, shifted, then sign extended to 64 bits.
![Pasted image 20251220053240](../../Files/Attachments/Pasted%20image%2020251220053240.png)
![Pasted image 20251220053629](../../Files/Attachments/Pasted%20image%2020251220053629.png)
### sraiw, sraw
![Pasted image 20251220061625](../../Files/Attachments/Pasted%20image%2020251220061625.png)
![Pasted image 20251220061645](../../Files/Attachments/Pasted%20image%2020251220061645.png)
![Pasted image 20251220054151](../../Files/Attachments/Pasted%20image%2020251220054151.png)
### srliw, srlw
![Pasted image 20251220061520](../../Files/Attachments/Pasted%20image%2020251220061520.png)
![Pasted image 20251220053956](../../Files/Attachments/Pasted%20image%2020251220053956.png)
