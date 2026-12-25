![](../../Files/Attachments/Pasted%20image%2020260727103823.png)
note: moving a byte is not supported

format:
![](../../Files/Attachments/Pasted%20image%2020260727120620.png)

---

The previous mechanism of following one path when a condition holds and another when it doesn't is simple and general and can be very inefficient on modern processor, so another way compilers implement this is by computing all outcomes from conditional operation and using a `mov` instruction to mover the correct one to the location we need:
![](../../Files/Attachments/Pasted%20image%2020260727100533.png)

This type of transfer is called code based on conditional data transfers and the other we saw previously is called code based on conditional control transfers.

The conditional data transfers is more efficient then conditional control transfer for this reason:
![](../../Files/Attachments/Pasted%20image%2020260727100934.png)

---

Unlike conditional jumps, the processor can execute conditional move instructions without having to predict the outcome of the test. The processor simply reads the source value (possibly from memory), checks the condition code, and then either updates the destination register or keeps it the same. 

but note that not all instructions can be compiled with conditional moves when there is too much computation in a branch or when we cannot just compute something in advance without a condition happens.

example :
```c
long cread(long *xp) {
    return (xp ? *xp : 0);
}
```

```asm
cread:
    movq    (%rdi), %rax    ; v = *xp        <- dereference happens FIRST
    testq   %rdi, %rdi      ; test xp
    movl    $0, %edx        ; ve = 0
    cmove   %rdx, %rax      ; if xp == 0, v = ve
    ret                     ; return v
```

executing `movq (%rdi), %rax` — **dereferencing the pointer**. If `xp` is actually `NULL` (0), this instruction will **crash the program** (segfault) before the code ever gets a chance to check whether `xp` was null and select the 0 instead.
