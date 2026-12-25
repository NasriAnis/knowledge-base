## ADD and SUB

These two either add or subtract something, the destination can either be r/mX or register the source operand can either be r/mX or register or immediate.

note that the source and the destination cannot both be memory r/mX, because that could allow memory to memory, which isn't allowed in x86.

## INC and DEC

- Single source/destination operand can be r/mX
- Increase or decrease the value by 1
- When optimized, compilers will tend to favor *not* using inc/dec, as directed by the Intel optimization guide. So their presence may be indicative of hand-written, or un-optimized code
- Modifies OF, SF, ZF, AF and PF. **CF is not modified** (unlike ADD/SUB), which is one reason compilers prefer `add reg, 1`

![Pasted image 20251120052239](../../Files/Attachments/Pasted%20image%2020251120052239.png)

## NEG

negate: `value = 0 - value`.
