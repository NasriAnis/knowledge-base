## SHL, SHR, SAL and SAR

This is equivalent to the shift left and shift right [C operators](../../Programming/C/C%20operators.md). when a shift occurs the bits that are sort of hidden after the operation are stored in the CF carry flag. Where as the new bits are 0.

SAR shift arithmetic right can be explicitly used with the shift right operator if operands are signed 

![Pasted image 20251120070634](../../Files/Attachments/Pasted%20image%2020251120070634.png)
This have to do with the negativeness of the operand. SHR != SAR if value negative

SAL shift arithmetic left actually behave like the SHL 
![Pasted image 20251120070914](../../Files/Attachments/Pasted%20image%2020251120070914.png)

## ROL and ROR

Unlike shifts (`SHL`/`SHR`) which lose bits off the edge, rotates **wrap bits around** — nothing is discarded.

### ROL — Rotate Left

```
Before: [ b7 | b6 | b5 | b4 | b3 | b2 | b1 | b0 ]
After:  [ b6 | b5 | b4 | b3 | b2 | b1 | b0 | b7 ]
                                               ↑
                                         wrapped around
```

The MSB (leftmost bit) wraps to the LSB position, and also gets copied into `CF`.

### ROR — Rotate Right

```
Before: [ b7 | b6 | b5 | b4 | b3 | b2 | b1 | b0 ]
After:  [ b0 | b7 | b6 | b5 | b4 | b3 | b2 | b1 ]
          ↑
    wrapped around
```

The LSB (rightmost bit) wraps to the MSB position, and also gets copied into `CF`.

### Flags

- **`CF`** — always gets the last bit that wrapped around
- **`OF`** — only defined for 1-bit rotates:
    - `ROL` by 1: `OF = CF XOR MSB` (set if sign bit changed)
    - `ROR` by 1: `OF = XOR of the two MSBs after rotate`
- For rotates by more than 1: `OF` is **undefined**
