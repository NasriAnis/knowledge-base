a procedure is an abstraction in software, its like a set of code that execute a set of actions with an optional return value similar to functions:

### Data transfer
via the register convention:
![](../../Files/Attachments/Pasted%20image%2020260830082054.png)

when a function has more than 6 integer or pointer arguments, the extra ones are passed through the stack.

example :
![](../../Files/Attachments/Pasted%20image%2020260830082412.png)

# Local storage in Registers
By convention, registers %rbx, %rbp, and %r12–%r15 are classified as callee- saved registers. When procedure P calls procedure Q, Q must preserve the values of these registers, ensuring that they have the same values when Q returns to P as they did when Q was called. Procedure Q can preserve a register value by either not changing it at all or by pushing the original value on the stack, altering it, and then popping the old value from the stack before returning. The pushing of register values has the effect of creating the portion of the stack frame labeled “Saved registers”.

All other registers, except for the stack pointer %rsp, are classified as caller-saved registers. This means that they can be modified by any function.
