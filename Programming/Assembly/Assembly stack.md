The stack is a last in, first out (LIFO) memory structure, and this means the last value pushed is the first value popped.

On x86, the `pop` instruction will take the value from the top of the stack and put it into a register.

Similarly, the `push` instruction will take the value in a register and push it onto the top of the stack.

## Stack pointer

you can also access the stack directly using the stack pointer.

On x86, the stack pointer is stored in the special register, `rsp`. `rsp` always stores the memory address of the top of the stack, i.e., the memory address of the last value pushed.

Similar to the memory levels, we can use `[rsp]` to access the value at the memory address in `rsp`.

example:
```
mov rbx, [rsp]        ; First value
mov rax, [rsp+0x8]    ; Second value
mov rdx, [rsp+0x10]   ; Third value (0x10 = 16)
mov rcx, [rsp+0x18]   ; Fourth value (0x18 = 24)

add rdx, rcx          ; Summing values...
add rdx, rbx
add rax, rdx          ; Final sum is now in RAX

; Preparation for division (RAX / 4)
mov rcx, 4            ; Move divisor into a register
xor rdx, rdx          ; Clear RDX (IMPORTANT: div uses RDX:RAX)
div rcx               ; RAX = RAX / RCX

push rax              ; Push result back to stack
```

## Stack frame

A function stack frame is a set of pointers and values pushed onto the stack to save things for later use and allocate space on the stack for function variables.

First, let's talk about the special register `rbp`, the Stack Base Pointer.

The `rbp` register is used to tell where our stack frame first started. As an example, say we want to construct some list (a contiguous space of memory) that is only used in our function. The list is 5 elements long, and each element is a `dword`. A list of 5 elements would already take 5 registers, so instead, we can make space on the stack!

The assembly would look like:

```assembly
; setup the base of the stack as the current top
mov rbp, rsp
; move the stack 0x14 bytes (5 * 4) down
; acts as an allocation
sub rsp, 0x14
; assign list[2] = 1337
mov eax, 1337
mov [rbp-0xc], eax
; do more operations on the list ...
; restore the allocated space
mov rsp, rbp
ret
```

Notice how `rbp` is always used to restore the stack to where it originally was. If we don't restore the stack after use, we will eventually run out. In addition, notice how we subtracted from `rsp`, because the stack grows down. To make the stack have more space, we subtract the space we need. The `ret` and `call` still work the same.

Consider the fact that to assign a value to `list[2]` we subtract 12 bytes (3 dwords). That is because the stack grows down and when we moved `rsp` our stack contains addresses <`rsp`, `rbp`.
