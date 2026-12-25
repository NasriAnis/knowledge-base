There are some instructions and concepts in ARM that cannot be translated into `x86`.
## Register ranges
For example using the `STM` we can store a range of registers inside a place in memory : `STM R1, {R6-R10}`, there `R6` will be stored at address `R1`, `R7` at `R1`+4, `R8` etc... Nonconsecutive registers can also be specified via comma separation (e.g., `{R1,R5,R8}`). 

In ARM assembly syntax register ranges are specified inside curly brackets.
## Base Registers update
Some instructions can optionally update the base register after a read/write operation, this is done by affixing an exclamation mark (!) after the register name.

for example : `STM R1!, {R6-R10}`, `R1` will be updated with the address immediately after where `R10` was stored.

This is the "address immediately after" where R10 was stored. This behavior is extremely useful for stack operations or copying blocks of memory, as it leaves the base register perfectly positioned to start the next store operation without overwriting the data you just saved.

If R1 initially pointed to address `0x2000`, the storage would look like this:
- **0x2000:** R6
- **0x2004:** R7
- **0x2008:** R8
- **0x200C:** R9
- **0x2010:** R10

After the instruction finishes, **R1 will be updated to `0x2014`**.
## The `#` key word
In ARM assembly, the hash symbol (`#`) is used to denote an **immediate value**.

An immediate value is a constant or a literal number that is encoded directly into the instruction itself, rather than being stored in a register or a memory address.

![](../../Files/Attachments/Pasted%20image%2020260411192916.png)

## Loading and storing data

We know that ARM is a load-store architecture, which mean data must be loaded into registers before performing operations on them.

Loading and storing data on ARM is done using the instructions `LDR`/`STR`, `LDM`/`STM` and `PUSH`/`POP`
### `LDR` and `STR`
These instructions load or store 1, 2 or 4 bytes.

## Barrel shifter

In ARM certain instructions can contain another arithmetic instruction that shifts or rotates a register. For example we can include a shift left by one (multiplication) inside the `MOV` instruction :

```
MOV R1, R0, LSL #1   ; R1 = R0 * 2
```

## Conditional execution

In addition to different state of execution ARM supports conditional execution. An instruction encodes certain arithmetic conditions that must be met in order for it to execute (e.g execute only if the result of the prev instruction is 0).

Constrasting with x86 every instruction executed unconditionally. (note that Conditional branches ≠ conditional execution in x86 `jne` etc are conditional branches).

ARM lets you slap a condition suffix on almost any instruction:

```
ADDEQ R0, R1, R2   ; only ADD if Zero flag is set
MOVNE R3, R4       ; only MOV if Zero flag is clear
LDRGT R5, [R6]     ; only load if Greater Than
```

In x86, you cannot do this with regular instructions. A MOV, ADD, SUB, etc. always executes — unconditionally. The CPU doesn't know or care about flags when running them.
The only x86 exceptions the text mentions are:

```
CMOV — conditional move (e.g., CMOVZ eax, ebx)
SETNE — sets a byte to 0 or 1 based on a flag
```
