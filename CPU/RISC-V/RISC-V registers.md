## Integer registers

32/64/128

| Number | ABI Name | Use                           | Description              |
| ------ | ------- | ------------------------------ | ------------------------ |
| x0     | zero    | zero                           | Hardwired constant 0     |
| x1     | ra      | return address                 | Return address for jumps |
| x2     | sp      | stack pointer                  | Stack pointer            |
| x3     | gp      | global pointer                 | Global pointer           |
| x4     | tp      | thread pointer                 | Thread pointer           |
| x5     | t0      | temporary                      | Caller-saved             |
| x6     | t1      | temporary                      | Caller-saved             |
| x7     | t2      | temporary                      | Caller-saved             |
| x8     | s0 / fp | saved register / frame pointer | Callee-saved             |
| x9     | s1      | saved register                 | Callee-saved             |
| x10    | a0      | argument 0 / return value 0    | Function args / return   |
| x11    | a1      | argument 1 / return value 1    | Function args / return   |
| x12    | a2      | argument 2                     | Function argument        |
| x13    | a3      | argument 3                     | Function argument        |
| x14    | a4      | argument 4                     | Function argument        |
| x15    | a5      | argument 5                     | Function argument        |
| x16    | a6      | argument 6                     | Function argument        |
| x17    | a7      | argument 7                     | Function argument        |
| x18    | s2      | saved register                 | Callee-saved             |
| x19    | s3      | saved register                 | Callee-saved             |
| x20    | s4      | saved register                 | Callee-saved             |
| x21    | s5      | saved register                 | Callee-saved             |
| x22    | s6      | saved register                 | Callee-saved             |
| x23    | s7      | saved register                 | Callee-saved             |
| x24    | s8      | saved register                 | Callee-saved             |
| x25    | s9      | saved register                 | Callee-saved             |
| x26    | s10     | saved register                 | Callee-saved             |
| x27    | s11     | saved register                 | Callee-saved             |
| x28    | t3      | temporary                      | Caller-saved             |
| x29    | t4      | temporary                      | Caller-saved             |
| x30    | t5      | temporary                      | Caller-saved             |
| x31    | t6      | temporary                      | Caller-saved             |

## Floating point registers

if F/D/Q extension is present

| Number | ABI Name | Use               | Description |
| ------ | ---- | ----------------- | ----------- |
| f0     | ft0  | temporary         |             |
| f1     | ft1  | temporary         |             |
| f2     | ft2  | temporary         |             |
| f3     | ft3  | temporary         |             |
| f4     | ft4  | temporary         |             |
| f5     | ft5  | temporary         |             |
| f6     | ft6  | temporary         |             |
| f7     | ft7  | temporary         |             |
| f8     | fs0  | saved register    |             |
| f9     | fs1  | saved register    |             |
| f10    | fa0  | argument / return |             |
| f11    | fa1  | argument / return |             |
| f12    | fa2  | argument          |             |
| f13    | fa3  | argument          |             |
| f14    | fa4  | argument          |             |
| f15    | fa5  | argument          |             |
| f16    | fa6  | argument          |             |
| f17    | fa7  | argument          |             |
| f18    | fs2  | saved register    |             |
| f19    | fs3  | saved register    |             |
| f20    | fs4  | saved register    |             |
| f21    | fs5  | saved register    |             |
| f22    | fs6  | saved register    |             |
| f23    | fs7  | saved register    |             |
| f24    | fs8  | saved register    |             |
| f25    | fs9  | saved register    |             |
| f26    | fs10 | saved register    |             |
| f27    | fs11 | saved register    |             |
| f28    | ft8  | temporary         |             |
| f29    | ft9  | temporary         |             |
| f30    | ft10 | temporary         |             |
| f31    | ft11 | temporary         |             |
