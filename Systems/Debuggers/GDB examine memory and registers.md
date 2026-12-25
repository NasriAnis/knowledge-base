# Examining Memory and Registers

When the program is stopped, you can inspect its state, including the contents of registers and memory.

## Examining Registers

You can view the contents of the CPU registers using the `info registers` and `print` commands.

| Command | Description |
| --- | --- |
| `info r` or `i r` | Display the values of all general-purpose registers. |
| `info r <reg1> <reg2>` | Display the values of specific registers (e.g., `info r rax rbx`). |
| `p $rax` | Print the value of the `$rax` register. |
| `p/x $rax` | Print the value of `$rax` in hexadecimal format. |

The `print` command requires a `$` prefix for register names, while `info registers` does not.

## Examining Memory with `x`

The `x` (for "examine") command is a powerful tool for inspecting memory. Its syntax is `x/nfu <address>`, where:

*   **n:** The number of units to display.
*   **f:** The format specifier.
*   **u:** The unit size.

**Format Specifiers (f):**

| Specifier | Description |
| --- | --- |
| `x` | Hexadecimal |
| `d` | Signed Decimal |
| `u` | Unsigned Decimal |
| `o` | Octal |
| `t` | Binary |
| `a` | Address |
| `c` | Character |
| `s` | Null-terminated string |
| `i` | Assembly instruction |

**Unit Sizes (u):**

| Specifier | Description | Size (bytes) |
| --- | --- | --- |
| `b` | Byte | 1 |
| `h` | Half-word | 2 |
| `w` | Word | 4 |
| `g` | Giant word | 8 |

**`x` Command Examples:**

| Command | Description |
| --- | --- |
| `x/16gx $rsp` | Display the top 16 giant words (8 bytes each) of the stack in hex. |
| `x/s 0x400510` | Display the null-terminated string at the address `0x400510`. |
| `x/10i $rip` | Disassemble the next 10 instructions from the instruction pointer. |
| `x/4wx $rbp-16` | Display 4 words (4 bytes each) in hex at the address 16 bytes below the base pointer. |

## Disassembling Code

You can view the assembly instructions of a function using the `disassemble` command.

| Command | Description |
| --- | --- |
| `disas` or `disassemble` | Disassemble the entire current function. |
| `disas <function>` | Disassemble a specific function (e.g., `disas main`). |
| `disas <address>` | Disassemble from a specific address. |
| `disas /r <function>` | Disassemble with raw instruction bytes. |
| `disas /s <function>` | Mix source code with assembly (requires debug symbols). |

## Automatic Display

The `display` command tells GDB to automatically print a value every time the program stops.

| Command | Description |
| --- | --- |
| `display/10i $rip` | Always show the next 10 instructions when the program stops. |
| `display/4gx $rsp` | Always show the top 4 values on the stack. |
| `info display` | List all active display expressions. |
| `undisplay <num>` | Stop displaying an expression. |

## Stack Backtrace

The `backtrace` command shows the current call stack.

| Command | Description |
| --- | --- |
| `bt` or `backtrace` | Show the function call stack. The most recent function is at the top. |
| `bt full` | Show the backtrace with local variables. |
