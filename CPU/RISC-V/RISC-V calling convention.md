| Name     | Number             | Purpose                            |
| -------- | ------------------ | ---------------------------------- |
| `a0–a7`  | `x10–x17`          | Function arguments / return values |
| `t0–t6`  | `x5–x7`, `x28–x31` | Temporaries                        |
| `s0–s11` | `x8–x9`, `x18–x27` | Saved registers                    |
| `sp`     | `x2`               | Stack pointer                      |
| `ra`     | `x1`               | Return address                     |

## Passing arguments

arguments are passed into registers from `a0` to `a7` from left to right the extra arguments are stored in the stack

![Pasted image 20251211135221](../../Files/Attachments/Pasted%20image%2020251211135221.png)

![Pasted image 20251211135414](../../Files/Attachments/Pasted%20image%2020251211135414.png)

## Return values

value returned from functions are returned in the `a0` register if its below or equal to 64bits or the `a0 and a1` registers if 128bits, with the `a0` being the least significant bits, and `a1` being the most significant one.

## Saved registers

note : the caller calls the callee

a callee save register belongs to the caller, if the callee needs to use these registers then it is the callee's responsibility to save the values, so it doesn't break things to the caller.

callee saved registers are preserved across procedure calls

The callee saved registers are from `s0` to `s11` ,`sp`

these registers are saved then reloaded by the callee.

caller save registers belong to the callee, so its the caller's responsibility to save the registers before a call to a subroutine, if it needs to ensure they don't change and to restore the registers after the call returns.

caller saved registers are not preserved across calls

the caller saved registers are from `t0-t6, a0-a7, ra`

![Pasted image 20251211141021](../../Files/Attachments/Pasted%20image%2020251211141021.png)

## 16-byte stack alignment

![Pasted image 20251208053318](../../Files/Attachments/Pasted%20image%2020251208053318.png)
