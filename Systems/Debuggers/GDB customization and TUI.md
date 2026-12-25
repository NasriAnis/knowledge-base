# Advanced GDB and Customization

This section covers more advanced GDB features, including how to customize your GDB environment.

## Using a GDB Commands File

Typing the same setup commands every time you start GDB can be tedious. To automate this, you can place your commands in a text file and execute it with the `-x` flag.

1.  **Create a commands file** (e.g., `~/.gdbinit` or a project-specific `.gdbinit`). The file should contain one GDB command per line.

2.  **Example `.gdbinit` for x86-64:**
    ```
    # Display settings
    display/10i $rip
    display/10gx $rsp

    # Display key registers
    display/x $rbp
    display/x $rax
    display/x $rbx
    display/d $rcx
    display/x $rdx
    display/x $rdi
    display/x $rsi

    # Start the program and break at main
    # start
    ```
    *Note: The `start` command will run the program immediately. You may want to comment it out if you prefer to start the program manually.*

3.  **Start GDB with the commands file:**
    ```bash
    gdb -x my_commands.txt ./my_program
    ```
    If you name your file `.gdbinit` and place it in your home directory (`~/`) or the current working directory, GDB will load it automatically.

## GDB Text User Interface (TUI)

GDB has a built-in Text User Interface (TUI) that can provide a more visual debugging experience right in your terminal.

| Command | Action |
| --- | --- |
| `layout src` | Show source code. |
| `layout asm` | Show assembly code. |
| `layout regs` | Show register values. |
| `layout split` | Show source and assembly. |
| `C-x a` or `tui disable` | Exit TUI mode. |
| `C-x o` | Switch active window. |
| `C-x 2` | Toggle split layout. |

The TUI is useful for getting a constant view of your code and registers without having to re-type `disas` or `info r`.

## Changing Disassembly Flavor

GDB defaults to AT&T assembly syntax on x86. If you prefer Intel syntax, you can change it.

| Command | Description |
| --- | --- |
| `set disassembly-flavor intel` | Switch to Intel syntax (e.g., `mov rax, rbx`). |
| `set disassembly-flavor att` | Switch back to AT&T syntax (e.g., `mov %rbx, %rax`). |

Placing `set disassembly-flavor intel` in your `.gdbinit` is a common customization.

## Documentation

For more in-depth information, refer to the official GDB documentation.

*   **Official Manual:** [https://sourceware.org/gdb/current/onlinedocs/gdb/](https://sourceware.org/gdb/current/onlinedocs/gdb/)
*   **GDB Wiki:** [https://sourceware.org/gdb/wiki/](https://sourceware.org/gdb/wiki/)
