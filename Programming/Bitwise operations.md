this means using the and, or, xor and not operators in bits. [x86 AND OR XOR NOT TEST](../CPU/x86/x86%20AND%20OR%20XOR%20NOT%20TEST.md), or the Shift [x86 shifts and rotates](../CPU/x86/x86%20shifts%20and%20rotates.md)
## Bitwise Operators Table

| Operator        | Name                     | Description                                   | Example (binary)                   | Result         |
| --------------- | ------------------------ | --------------------------------------------- | ---------------------------------- | -------------- |
| `&`             | AND                      | Keeps a bit **only if both** bits are 1       | `1101 & 1011`                      | `1001`         |
| `\|` | OR | Keeps a bit if **either** bit is 1 | `1100 \| 1010` | `1110` |
| `^`             | XOR                      | Keeps a bit if the two bits are **different** | `1101 ^ 1011`                      | `0110`         |
| `~`             | NOT (bitwise invert)     | Flips every bit (0→1, 1→0)                    | `~ 0000 1111`                      | `1111 0000`    |
| `<<`            | Left shift               | Shift bits left, filling with 0               | `0001 << 2`                        | `0100`         |
| `>>`            | Right shift (arithmetic) | Shift bits right, filling with **sign bit**   | `1000 >> 2`                        | `1110`         |
| `>>>` (Java/JS) | Logical right shift      | Shift right, filling with **0**               | `1000 >>> 2`                       | `0010`         |
#### AND (&)
Most commonly & is used to clear a set of bits from a bit vector. For any value x, x&0 is 0, and x&1 is x. So if you AND a vector with 3, it selects only the two rightmost bits, and sets the rest to 0.

In this context, the value 3 is called a “mask” because it selects some bits and masks the rest.
#### OR (|)
Used to set bits. for any x, x|0 is x, and x|1 is 1. So if you OR a vector with 3, it sets the rightmost bits, and leaves the rest alone.
#### XOR (^)
Used to flip a set of bits. if you XOR a vector with 3, it flips the rightmost bits and leaves the rest alone.
#### Shift operations (<<, >>)
C also provides shift operators, << and >>, which shift bits left and right. Each left shift doubles a number, so 5 << 1 is 10, and 5 << 2 is 20. Each right shift divides by two (rounding down), so 5 >> 1 is 2 and 2 >> 1 is 1.
