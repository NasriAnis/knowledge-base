# Stepping and Execution Flow

Once the program is stopped at a breakpoint, you can control its execution step-by-step.

## Stepping Commands

GDB provides several commands for fine-grained control over program execution.

| Command | Description |
| --- | --- |
| `s` or `step` | Step one source line, **stepping into** any function calls. |
| `si` or `stepi` | Step one assembly instruction, **stepping into** any function calls. |
| `n` or `next` | Step one source line, **stepping over** any function calls. |
| `ni` or `nexti` | Step one assembly instruction, **stepping over** any function calls. |

**Key Difference: `step` vs. `next`**

*   `step` (`s` or `si`): If the next line or instruction is a function call, GDB will jump into that function and stop at its first instruction.
*   `next` (`n` or `ni`): If the next line or instruction is a function call, GDB will execute the entire function and stop at the instruction *after* the function call.

## Continuing and Finishing

| Command | Description |
| --- | --- |
| `c` or `continue` | Resume program execution until the next breakpoint is hit or the program finishes. |
| `fin` or `finish` | Execute the rest of the current function and stop at the instruction after the function returns. This is useful if you have accidentally stepped into a function you are not interested in. |
| `until <location>` | Continue execution until a specific location is reached within the current stack frame. This is useful for getting out of loops. |

**Example Usage:**

Imagine you are stopped at a `call` instruction.

*   If you use `si`, you will jump to the first instruction of the called function.
*   If you use `ni`, the entire function will execute, and you will stop at the instruction immediately following the `call`.

To re-execute the previous command, you can just press `Enter` on an empty line. This is particularly useful when stepping repeatedly.
