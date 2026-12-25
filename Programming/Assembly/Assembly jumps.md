This involves using instructions to both indirectly and directly control the special register `rip`, the instruction pointer. using instructions such as `jmp`, `call`, `cmp`, and their alternatives to implement the requested behavior.

There are two major ways to manipulate control flow:
- Through a jump
- Through a call
## jump
There are two types of jumps:
- Unconditional jumps
- Conditional jumps
#### Unconditional
Unconditional jumps always trigger and are not based on the results of earlier instructions.

For all jumps, there are three types:
- Relative jumps: jump + or - the next instruction.
- Absolute jumps: jump to a specific address.
- Indirect jumps: jump to the memory address specified in a register.
##### Absolute
In x86, absolute jumps (jump to a specific address) are accomplished by first loading the target address into a general-purpose register (we'll call this placeholder `reg`), then doing `jmp reg`

## Relative jumps

Here, we are focusing on relative jumps. This means you will tell the CPU to “jump forward a certain number of bytes from where you are currently executing.” This is useful because your code can move in memory and the jump will still reach the correct target.

To implement a relative jump, you will need a few tools:
- `labels`: Instead of calculating addresses manually, you can use labels as placeholders. The assembler will automatically calculate the offset from your jump instruction to the label.
- `nop` (No Operation): A single-byte instruction that does nothing. It is predictable in size and can be used as filler to create an exact distance for your jump.
- `.rept` (Repeat Directive): A directive that tells the assembler to repeat a given instruction multiple times: [GNU Assembler Manual](https://ftp.gnu.org/old-gnu/Manuals/gas-2.9.1/html_chapter/as_7.html) This is perfect for generating a block of `nop` instructions without typing each one individually.

[site](https://ftp.gnu.org/old-gnu/Manuals/gas-2.9.1/html_chapter/as_toc.html#TOC116)

Repeat the sequence of lines between the `.rept` directive and the next `.endr` directive count times.

For example, assembling
```
.rept   3
.long   0
.endr
```

is equivalent to assembling
```
.long   0
.long   0
.long   0
```

## If-else with jumps

an if-else structure exists to do things like:

```plaintext
if x is even:
    is_even = 1
else:
    is_even = 0
```

This should look familiar since it is implementable in only bit-logic, which you've done in a prior level. In these structures, we can control the program's control flow based on dynamic values provided to the program.

Implementing the above logic with jmps can be done like so:

```assembly
; assume rdi = x, rax is output
; rdx = rdi mod 2
mov rax, rdi
mov rsi, 2
xor rdx, rdx   ; clear rdx before div
div rsi
; remainder is 0 if even
cmp rdx, 0
; jump to not_even code if it's not 0
jne not_even
; fall through to even code
mov rbx, 1
jmp done
; jump to this only when not_even
not_even:
mov rbx, 0
done:
mov rax, rbx
; more instructions here
```

Often though, you want more than just a single 'if-else'. Sometimes you want two if checks, followed by an else. To do this, you need to make sure that you have control flow that 'falls-through' to the next `if` after it fails. All must jump to the same `done` after execution to avoid the else.

There are many jump types in x86, it will help to learn how they can be used. Nearly all of them rely on something called the ZF, the Zero Flag. The ZF is set to 1 when a `cmp` is equal, 0 otherwise.
Using the above knowledge, implement the following:

```plaintext
if [x] is 0x7f454c46:
    y = [x+4] + [x+8] + [x+12]
else if [x] is 0x00005A4D:
    y = [x+4] - [x+8] - [x+12]
else:
    y = [x+4] * [x+8] * [x+12]
```

Where:

- `x = rdi`, `y = rax`.

Assume each dereferenced value is a signed dword. This means the values can start as a negative value at each memory position.

```
  GNU nano 8.7                           asmcrash.s                                      
.intel_syntax noprefix
.global _start
_start:
mov eax, [rdi]
mov ebx, [rdi+4]
mov ecx, [rdi+8]
mov edx, [rdi+12]

cmp eax, 0x7f454c46
je eql1

cmp eax, 0x00005A4D
je eql2

imul ebx, ecx
imul ebx, edx
jmp finish

eql1:
        add ebx, ecx
        add ebx, edx
        jmp finish

eql2:
        sub ebx, ecx
        sub ebx, edx
        jmp finish

finish:
mov eax, ebx
```
