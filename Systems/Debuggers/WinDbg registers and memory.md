# WinDbg: Examining and Modifying Registers and Memory

A core part of debugging is inspecting the state of the program. This is done by examining the contents of the CPU registers and the program's memory.

## 1. Registers

Registers are small, fast storage locations within the CPU that are used to hold the most immediate data, such as the address of the next instruction to execute, the address of the top of the stack, and arguments to functions.

### Viewing Registers

The `r` command is used to display the contents of registers.

| Command             | Description                                                                                          |
| ------------------- | ---------------------------------------------------------------------------------------------------- |
| `r`                 | Display all registers.                                                                               |
| `r <register_name>` | Display a specific register. For example, `r rax`.                                                   |
| `r <reg1>, <reg2>`  | Display multiple specific registers.                                                                 |
| `r` (in source mode)| In source code view, `r` can be used to display variables.                                           |

**Example:**

```
0:000> r rax, rsp, rbp
rax=0000000000000000 rsp=0000005b6aefe850 rbp=0000005b6aefe9e0
```

### Modifying Registers

You can also use the `r` command to change the value of a register.

```
r <register_name> = <value>
```

**Example:**

```
0:000> r rax = 100
0:000> r rax
rax=0000000000000100
```

### Key Registers (x64)

-   `rip` (Instruction Pointer): Holds the memory address of the **next** instruction to be executed. This is the most important register for tracking program flow.
-   `rsp` (Stack Pointer): Points to the top of the current stack. The stack is used for local variables and function call management.
-   `rbp` (Base Pointer): Points to the base of the current stack frame, providing a stable reference point for accessing local variables and arguments.
-   `rax`, `rbx`, `rcx`, `rdx`: General-purpose registers, often used for arguments and return values. `rax` typically holds the return value of a function.
-   `r8`, `r9`, `r10`, `r11`, `r12`, `r13`, `r14`, `r15`: More general-purpose registers.

## 2. Memory

You can view and modify the program's memory using the `d*` (display) and `e*` (edit) families of commands.

### Displaying Memory (`d*`)

These commands display memory contents in different formats. The general syntax is `d<format> <address> L<count>`.

-   `<address>`: The memory address to start at (e.g., a raw address like `0x14fdf4` or a register like `rsp`).
-   `L<count>`: An optional parameter to specify how many units to display.

| Command         | Format                     | Description                                            |
| --------------- | -------------------------- | ------------------------------------------------------ |
| **`db`**        | Bytes                      | Display raw byte values and their ASCII representation. |
| **`dw`**        | Words (2 bytes)            | Display memory in 2-byte chunks.                       |
| **`dd`**        | Double-words (4 bytes)     | Display memory in 4-byte chunks.                       |
| **`dq`**        | Quad-words (8 bytes)       | Display memory in 8-byte chunks.                       |
| **`da`**        | ASCII String               | Display as a null-terminated ASCII string.             |
| **`du`**        | Unicode String             | Display as a null-terminated Unicode string.           |
| **`dp`**        | Pointer-sized values       | Display an array of pointers.                          |

**Example:**

Display 16 bytes (`L10`, counts are in hex) starting at the address pointed to by `rsp`.

```
0:000> db rsp L10
0000005b`6aefe850  00 00 00 00 00 00 00 00 50 e9 ef 6a 5b 00 00 00
```

### Modifying Memory (`e*`)

The `e*` commands are the counterparts to the `d*` commands and are used to edit memory.

| Command         | Format                 | Description                             |
| --------------- | ---------------------- | --------------------------------------- |
| **`eb`**        | Bytes                  | Edit one or more bytes.                 |
| **`ew`**        | Words (2 bytes)        | Edit a word.                            |
| **`ed`**        | Double-words (4 bytes) | Edit a double-word.                     |
| **`eq`**        | Quad-words (8 bytes)   | Edit a quad-word.                       |
| **`ea`**        | ASCII String           | Write a null-terminated ASCII string.   |
| **`eu`**        | Unicode String         | Write a null-terminated Unicode string. |

**Example:**

Write the 4-byte value `0xdeadbeef` to the address pointed to by `rsp`.

```
0:000> ed rsp deadbeef
0:000> dd rsp L1
0000005b`6aefe850  deadbeef
```

## 3. Following Pointers

A very common task is to examine the memory that a pointer is pointing to. Use the register directly if it holds the address, or `poi()` if the address is itself stored in memory.

**Example:**

Let's say the `rax` register contains a pointer to a string.

1.  First, look at the value of `rax`.
    ```
    0:000> r rax
    rax=000000c1e8e8a050
    ```
2.  Now, display the memory at that address as a Unicode string.
    ```
    0:000> du 000000c1e8e8a050
    000000c1`e8e8a050  "Hello, World!"
    ```

You can also do this in one step:

```
0:000> du @rax
000000c1`e8e8a050  "Hello, World!"
```
