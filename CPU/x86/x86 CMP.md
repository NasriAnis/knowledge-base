# CMP - Compare Two Operands

- "The comparison is performed by subtracting the second operand from the first operand and then setting the status flags in the same manner as the SUB instruction."
- What's the difference from just doing SUB? Difference is that with SUB the result has to be stored somewhere. With CMP the result is computed, the flags are set, but the result is discarded
- Modifies CF, OF, SF, ZF, AF, and PF
```asm
cmp dword ptr [rsp+4],eax
jne 0000000140001033
Is "[rsp+4] != eax"?

cmp dword ptr [rsp+4],eax
jle 0000000140001043
Is "[rsp+4] <= eax"?
(Signed, because "less", not "below")

cmp dword ptr [rsp+4],eax
jae 0000000140001053
Is "[rsp+4] >= eax"?
(Unsigned, because "above", not "greater")
```

- Warning: Operands are backwards in AT&T syntax, so you can't just drop the operation in-between the operands!

[x86 Jcc](x86%20Jcc.md)
