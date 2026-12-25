- and = &
- or = |
- xor = ^
- not = ~

## TEST

test is a logical compare, computes the bit-wise AND from [x86 AND OR XOR NOT TEST](x86%20AND%20OR%20XOR%20NOT%20TEST.md) of the first operand and the second operand and sets the SF, ZF, and PF status flags according to the result. 

The test doesn't store any result.

Widely used in code like the following `test rax, rax` that's just `if (rax == NULL)` or `if (result == 0)` or compute if one of the bits in a register is set or not :
- **Null/zero check** — `test rax, rax` is the idiomatic way to check if a register is zero (cheaper than `cmp rax, 0`)
- **Bit testing** — `test al, 1` checks if the lowest bit is set (i.e. odd/even)
- **Flag testing** — `test eax, 0x80000000` checks the sign bit
