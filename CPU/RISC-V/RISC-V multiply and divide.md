The M extension: multiplication, division and remainder in RISC-V.

Multiplying two registers gives a result twice as wide, so one instruction keeps the low half and others keep the high half. XLEN is the register width (32 or 64).

| Instruction | Effect | Operands |
|---|---|---|
| `mul rd, rs1, rs2` | low XLEN bits of `rs1 * rs2` | signed or unsigned |
| `mulh rd, rs1, rs2` | high XLEN bits | signed * signed |
| `mulhu rd, rs1, rs2` | high XLEN bits | unsigned * unsigned |
| `mulhsu rd, rs1, rs2` | high XLEN bits | signed * unsigned |
| `div rd, rs1, rs2` | `rs1 / rs2`, rounded towards zero | signed |
| `divu rd, rs1, rs2` | `rs1 / rs2`, rounded towards zero | unsigned |
| `rem rd, rs1, rs2` | `rs1 % rs2` | signed |
| `remu rd, rs1, rs2` | `rs1 % rs2`, or `rs1 - rs2*(rs1/rs2)` | unsigned |

Integer division has no fractional part, so the remainder needs its own instruction.

The word versions (RV64, used for `int`) work on the bottom 32 bits and sign extend the 32-bit result to 64 bits: `mulw`, `divw`, `divuw`, `remw`, `remuw`.

## Images
### How binary multiplication works
![Pasted image 20251222130946](../../Files/Attachments/Pasted%20image%2020251222130946.png)
### mul, mulh, mulhu, mulhsu
For `mulhu`, `__int128` is used so the integer has 128 bits.
![Pasted image 20251222131255](../../Files/Attachments/Pasted%20image%2020251222131255.png)
![Pasted image 20251223110214](../../Files/Attachments/Pasted%20image%2020251223110214.png)
![Pasted image 20251222140049](../../Files/Attachments/Pasted%20image%2020251222140049.png)
![Pasted image 20251223110823](../../Files/Attachments/Pasted%20image%2020251223110823.png)
### 128-bit * 128-bit multiplication
![Pasted image 20251222145831](../../Files/Attachments/Pasted%20image%2020251222145831.png)
### div, divu
![Pasted image 20251223105621](../../Files/Attachments/Pasted%20image%2020251223105621.png)
![Pasted image 20251222131739](../../Files/Attachments/Pasted%20image%2020251222131739.png)
### rem, remu
![Pasted image 20251223105901](../../Files/Attachments/Pasted%20image%2020251223105901.png)
![Pasted image 20251222132151](../../Files/Attachments/Pasted%20image%2020251222132151.png)
### mulw, divw, divuw
![Pasted image 20251223105135](../../Files/Attachments/Pasted%20image%2020251223105135.png)
![Pasted image 20251223105819](../../Files/Attachments/Pasted%20image%2020251223105819.png)
![Pasted image 20251223105248](../../Files/Attachments/Pasted%20image%2020251223105248.png)
![Pasted image 20251223105301](../../Files/Attachments/Pasted%20image%2020251223105301.png)
### remw, remuw
![Pasted image 20251223105945](../../Files/Attachments/Pasted%20image%2020251223105945.png)
![Pasted image 20251223105328](../../Files/Attachments/Pasted%20image%2020251223105328.png)

- [OST2 lesson on mulh](https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch1005_IntroRISCV+2024_v1/block-v1:OpenSecurityTraining2+Arch1005_IntroRISCV+2024_v1+type@sequential+block@c243934cee744ae9ad685dceaded5dac/block-v1:OpenSecurityTraining2+Arch1005_IntroRISCV+2024_v1+type@vertical+block@3ec211a2f1464a6dafc10dd79c639e1e)
- [OST2 lesson on 128-bit multiplication](https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch1005_IntroRISCV+2024_v1/block-v1:OpenSecurityTraining2+Arch1005_IntroRISCV+2024_v1+type@sequential+block@11c4e49cc0314acfa364936ab1667c80/block-v1:OpenSecurityTraining2+Arch1005_IntroRISCV+2024_v1+type@vertical+block@07e83a6c9503410a8e6d8c6f4fbff504)
