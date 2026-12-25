## DIV - IDIV
DIV is used for unsigned division.

- Four forms
  - Unsigned divide ax by r/m8, al = quotient, ah = remainder
  - Unsigned divide dx:ax by r/m16, ax = quotient, dx = remainder
  - Unsigned divide edx:eax by r/m32, eax = quotient, edx = remainder
  - Unsigned divide rdx:rax by r/m64, rax = quotient, rdx = remainder
- If dividend is 32/64bits, for an unsigned `div`, edx/rdx will just be set to 0 by the compiler before the instruction (as occurred in the MulDivExample.c code)
- If the divisor is 0, a divide by zero exception is raised.

![Pasted image 20251121063851](../../Files/Attachments/Pasted%20image%2020251121063851.png)

IDIV is used for signed divide.

## CDQ and CQO

CDQ (Convert Doubleword to Quadword) sign-extends EAX into EDX:EAX (EDX becomes 0x00000000 or 0xFFFFFFFF depending on EAX's sign bit). Compilers emit it right before a signed `idiv`. The 64-bit version is CQO (RAX into RDX:RAX).
