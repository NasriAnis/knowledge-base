# Working with Breakpoints

Breakpoints are essential for stopping program execution at specific points to examine the program's state.

## Setting Breakpoints

You can set breakpoints using the `break` command (or its shorthand `b`).

| Command | Description |
| --- | --- |
| `b main` | Set a breakpoint at the beginning of the `main` function. |
| `b file.c:10` | Set a breakpoint at line 10 of `file.c`. |
| `b *0xdeadbeef` | Set a breakpoint at a specific memory address. |
| `b +10` | Set a breakpoint 10 lines from the current position. |
| `b my_function` | Set a breakpoint at the beginning of `my_function`. |

When you set a breakpoint, GDB will assign it a number. You can use this number to manage the breakpoint.

## Listing and Managing Breakpoints

You can manage breakpoints with the following commands:

| Command | Description |
| --- | --- |
| `info b` | List all breakpoints, including their number, status, and location. |
| `d <num>` | Delete the breakpoint with the specified number. |
| `d` | Delete all breakpoints. |
| `disable <num>` | Disable the breakpoint with the specified number. |
| `enable <num>` | Enable the breakpoint with the specified number. |
| `clear <location>` | Clear a breakpoint at a specific location (e.g., `clear main`). |

## Conditional Breakpoints

You can also set breakpoints that only trigger when a certain condition is true.

```gdb
(gdb) break my_function if x == 10
```

This will set a breakpoint at `my_function` that only stops execution if the variable `x` is equal to 10.

## Temporary Breakpoints

If you only need to stop at a location once, you can use a temporary breakpoint.

| Command | Description |
| --- | --- |
| `tbreak <location>` | Set a temporary breakpoint that is automatically deleted after it is hit. |
| `until <location>` | Run the program until it reaches a certain address or line number in the current stack frame. |

`until` is useful for getting out of loops. If you are at the beginning of a loop, `until` will execute the loop and stop after it has finished.
