# GDB Basics

This file covers the basic commands for starting and running a program in GDB.

## Starting GDB

You can start GDB by simply typing `gdb` in your terminal. However, it's more common to start it with a program to debug.

| Command | Description |
| --- | --- |
| `gdb ./program` | Start GDB with the specified program. The program is loaded, but not run. |
| `gdb -q ./program` | Start GDB in quiet mode to suppress the introductory message. |
| `gdb --args ./program <args>` | Start GDB and pass arguments to the program. |

Once inside GDB, you can load a program using the `file` command:

```gdb
(gdb) file ./my_program
```

To exit GDB, use the `quit` or `q` command.

## Running a Program

Once a program is loaded, you can run it with the following commands.

| Command | Description |
| --- | --- |
| `r` or `run` | Run the program from the beginning. |
| `r <args>` | Run the program with the specified arguments. |
| `start` | Start the program and automatically stop at the `main` function. |

When you run a program, it will execute until it finishes, encounters a breakpoint, or is interrupted by a signal (eg., a segmentation fault).

## A Basic Debugging Flow

Here is a simple workflow for starting a debugging session:

1.  **Start GDB with your program:**
    ```bash
    gdb ./my_program
    ```

2.  **Set a breakpoint at the `main` function:**
    ```gdb
    (gdb) b main
    ```

3.  **Run the program:**
    ```gdb
    (gdb) r
    ```
    The program will start and stop at the `main` function.

4.  **Disassemble the current function to see the assembly code:**
    ```gdb
    (gdb) disas
    ```

5.  **Step through the code:**
    *   `si` (step instruction) to execute one assembly instruction at a time.
    *   `ni` (next instruction) to execute one assembly instruction, stepping over function calls.

6.  **Continue execution:**
    ```gdb
    (gdb) c
    ```
    The program will continue until the next breakpoint or until it terminates.
