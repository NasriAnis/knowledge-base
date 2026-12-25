# Modifying Registers and Memory

GDB allows you to modify the state of the program by changing the values of registers and memory while it is running. This is a powerful feature for testing hypotheses and exploring program behavior.

## Modifying Registers

You can change the value of a register using the `set` command or the `print` command.

| Command | Description |
| --- | --- |
| `set $reg = <value>` | Set the value of a register. |
| `p $reg = <value>` | Same as `set`, but also prints the new value. |

**Examples:**

```gdb
# Set the RAX register to 0
(gdb) set $rax = 0

# Set the RDI register to the address of a string
(gdb) set $rdi = 0x400510

# Set the lower 16 bits of RAX (the AX register)
(gdb) set $ax = 0xffff
```

A particularly useful "register" to modify is the instruction pointer (`$rip` on x86-64, `$pc` on RISC-V), which changes the flow of execution.

```gdb
# Jump to a different location in the code
(gdb) set $rip = 0x401142
```

## Modifying Memory

You can also use the `set` command to write values to memory. It's often helpful to provide a C-style type cast to specify the size of the data you want to write.

**Syntax:** `set {<type>}<address> = <value>`

**Common Types and Sizes:**

| Type | Size |
| --- | --- |
| `{char}` | 1 byte |
| `{short}` | 2 bytes |
| `{int}` | 4 bytes |
| `{long}` | 4 or 8 bytes (architecture dependent) |
| `{long long}` | 8 bytes |

**Examples:**

```gdb
# Examine a giant word (8 bytes) on the stack
(gdb) x/xg $rsp
0x7fffffffe038: 0x00007ffff7ded0b3

# Overwrite the first byte at that location with 0xff
(gdb) set {char}$rsp = 0xff
(gdb) x/xg $rsp
0x7fffffffe038: 0x00007ffff7ded0ff

# Overwrite the first 4 bytes with a new value
(gdb) set {int}$rsp = 0xdeadbeef
(gdb) x/xg $rsp
0x7fffffffe038: 0x00007fffdeadbeef

# Overwrite the entire 8-byte value
(gdb) set {long long}$rsp = 0x1337c0de1337c0de
(gdb) x/xg $rsp
0x7fffffffe038: 0x1337c0de1337c0de
```

**Note:** When writing a value that is smaller than the specified type, GDB will zero-extend it. For example, `set {short}$rsp = 0xff` will write the value `0x00ff` to memory.
