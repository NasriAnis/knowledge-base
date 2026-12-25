## GDB Quick Reference

This is a quick reference for the most common GDB commands.

### Starting GDB

| Command | Description |
| --- | --- |
| `gdb ./program` | Start GDB with the specified program. |
| `gdb -q ./program` | Start GDB quietly. |
| `file ./program` | Load a program into GDB. |
| `gdb -x file.cfg` | Execute GDB commands from a file. |
| `q` | Quit GDB. |

### Running and Execution

| Command | Description |
| --- | --- |
| `r` | Run the program. |
| `r <args>` | Run the program with arguments. |
| `start` | Start the program and stop at the main function. |
| `c` or `continue` | Continue execution until the next breakpoint. |
| `until <address>` | Run until a specific address is reached (temporary breakpoint). |

### Breakpoints

| Command | Description |
| --- | --- |
| `b <location>` | Set a breakpoint at a location (e.g., `main`, `file.c:10`, `*0x1234`). |
| `info b` | List all breakpoints. |
| `d <num>` | Delete a breakpoint. |
| `disable <num>` | Disable a breakpoint. |
| `enable <num>` | Enable a breakpoint. |
| `clear <location>` | Clear a breakpoint at a location. |

### Stepping

| Command | Description |
| --- | --- |
| `s` or `step` | Step one source line, stepping into functions. |
| `si` or `stepi` | Step one assembly instruction, stepping into functions. |
| `n` or `next` | Step one source line, stepping over functions. |
| `ni` or `nexti` | Step one assembly instruction, stepping over functions. |
| `fin` or `finish` | Execute until the current function returns. |

### Examining Data

| Command | Description |
| --- | --- |
| `p <expr>` | Print the value of an expression. |
| `p/f <expr>` | Print with a specific format (e.g., `p/x $rax`). |
| `x/nfu <addr>` | Examine memory at an address. |
| `info r` | Show the values of all registers. |
| `info r <reg>` | Show the value of a specific register. |
| `disas` | Disassemble the current function. |
| `disas <loc>` | Disassemble a specific location. |
| `bt` | Show a backtrace of the call stack. |
| `display <expr>` | Automatically display an expression's value when the program stops. |

### Modifying Data

| Command | Description |
| --- | --- |
| `set var <var>=<val>` | Set a variable's value. |
| `set {type}<addr>=<val>` | Set memory at an address to a value. |
| `set $reg=<val>` | Set a register's value. |

### Format Specifiers for `x` and `print`

**Format:** `x/[n][f][u] <address>`

*   **n:** Number of units to display.
*   **f:** Format specifier:
    *   `x`: Hexadecimal
    *   `d`: Signed decimal
    *   `u`: Unsigned decimal
    *   `o`: Octal
    *   `t`: Binary
    *   `a`: Address
    *   `c`: Char
    *   `s`: String
    *   `i`: Instruction
*   **u:** Unit size:
    *   `b`: Byte (1 byte)
    *   `h`: Half-word (2 bytes)
    *   `w`: Word (4 bytes)
    *   `g`: Giant word (8 bytes)

## More commands

### Starting and stopping

|Command|Effect|
|---|---|
|`quit`|Exit GDB|
|`run`|Run your program (give command-line arguments here)|
|`kill`|Stop your program|

### Breakpoints

|Command|Effect|
|---|---|
|`break multstore`|Set breakpoint at entry to function `multstore`|
|`break *0x400540`|Set breakpoint at address `0x400540`|
|`delete 1`|Delete breakpoint 1|
|`delete`|Delete all breakpoints|

### Execution

|Command|Effect|
|---|---|
|`stepi`|Execute one instruction|
|`stepi 4`|Execute four instructions|
|`nexti`|Like `stepi`, but proceed through function calls|
|`continue`|Resume execution|
|`finish`|Run until current function returns|

### Examining code

|Command|Effect|
|---|---|
|`disas`|Disassemble current function|
|`disas multstore`|Disassemble function `multstore`|
|`disas 0x400544`|Disassemble function around address `0x400544`|
|`disas 0x400540, 0x40054d`|Disassemble code within specified address range|
|`print /x $rip`|Print program counter in hex|

### Examining data

| Command                          | Effect                                                          |
| -------------------------------- | --------------------------------------------------------------- |
| `print $rax`                     | Print contents of `%rax` in decimal                             |
| `print /x $rax`                  | Print contents of `%rax` in hex                                 |
| `print /t $rax`                  | Print contents of `%rax` in binary                              |
| `print 0x100`                    | Print decimal representation of `0x100`                         |
| `print /x 555`                   | Print hex representation of `555`                               |
| `print /x ($rsp+8)`              | Print contents of `%rsp` plus 8 in hex                          |
| `print *(long *) 0x7fffffffe818` | Print long integer at address `0x7fffffffe818`                  |
| `print *(long *) ($rsp+8)`       | Print long integer at address `%rsp + 8`                        |
| `x/2g 0x7fffffffe818`            | Examine two (8-byte) words starting at address `0x7fffffffe818` |
| `x/20b multstore`                | Examine first 20 bytes of function `multstore`                  |

### Useful information

|Command|Effect|
|---|---|
|`info frame`|Information about current stack frame|
|`info registers`|Values of all the registers|
|`help`|Get information about GDB|

## Memory map

info proc map : displays the **virtual memory layout** of the process currently being debugged.
