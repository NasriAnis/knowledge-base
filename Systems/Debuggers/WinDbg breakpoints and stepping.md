## WinDbg: Controlling Execution and Breakpoints

Once a binary is loaded, the next step is to control its execution. This is done using breakpoints and stepping commands.

### 1. The Initial Breakpoint

When you start a new process in WinDbg, it doesn't run freely. The debugger pauses the program at an "initial breakpoint" inside the Windows loader (`ntdll.dll`). This happens *after* your program and its necessary libraries (like `.dll` files) are loaded into memory, but *before* your program's main code (e.g., the `main()` function) is executed.

This initial pause is your first opportunity to set up your debugging environment:

-   Set breakpoints in your target's code.
-   Configure symbol paths.
-   Examine the initial memory layout.

#### Finding the "Real" Entry Point

The initial breakpoint is not at your program's entry point. To set a breakpoint at the actual beginning of your executable's code, you can use the `$exentry` pseudo-register. This is especially useful when you don't have symbols.

```
bp $exentry
```

This sets a breakpoint at the very first instruction of your executable. This is often C/C++ runtime code that sets up the environment before calling your `main()` function.

### 2. Controlling Program Execution

These are the fundamental commands for starting, stopping, and stepping through code.

| Command         | Shortcut      | Description                                                                                                                              |
| --------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **`g`** (Go)    | `F5`          | Resumes execution of the program until a breakpoint is hit, an event occurs, or the program ends.                                        |
| **(Break)**     | `Ctrl+Break`  | Pauses a running program and breaks into the debugger.                                                                                   |
| **`p`** (Step Over) | `F10`         | Executes the current line of code. If it's a function call, it executes the entire function and stops at the next line in the current function. |
| **`t`** (Step Into) | `F11`         | Executes the current line of code. If it's a function call, it steps *into* the function, pausing at its first instruction.           |
| **`gu`** (Go Up)  | `Shift + F11` | Executes until the current function returns, pausing at the instruction after the function call. This is useful for getting out of a function you stepped into by mistake. |

### 3. Software Breakpoints (`bp`)

Software breakpoints are the most common type. They work by replacing an instruction in memory with a special "break" instruction (`INT 3` on x86/x64). When the CPU executes this instruction, it triggers the debugger.

#### Setting Breakpoints

You can set a breakpoint at a specific address or, if you have symbols, at a function name.

```
bp <Address or Symbol>
```

**Examples:**

```
// Set a breakpoint at a specific memory address
bp 0x00401020

// Set a breakpoint at the main function (requires symbols)
bp myprogram!main

// Set a breakpoint at an API function
bp KERNEL32!CreateFileW
```

#### Conditional Breakpoints

You can make a breakpoint "conditional" so that it only breaks if a certain condition is true.

```
bp <Address or Symbol> ".if (<Condition>) { OptionalCommands } .else { gc }"
```

-   `<Condition>`: The condition to evaluate. If true, the debugger breaks; if false, `gc` continues.
-   `OptionalCommands`: Optional commands to execute when the breakpoint is hit (e.g., print the value of a register).

**Example:**

This command sets a breakpoint at `myprogram!processData` that only breaks if the `rax` register is 0.

```
bp myprogram!processData ".if (@rax == 0) { } .else { gc }"
```

### 4. Hardware Breakpoints (`ba`)

Hardware breakpoints (or "data breakpoints") use special debug registers in the CPU. They can break when memory is accessed, not just when code is executed. This is extremely powerful for tracking down memory corruption bugs.

The syntax is `ba <Access> <Size> <Address>`.

-   `<Access>`: `r` (read/write), `w` (write), `e` (execute).
-   `<Size>`: The size of the memory location to watch (1, 2, 4, or 8 bytes).
-   `<Address>`: The memory address to monitor.

**Example:**

This command sets a breakpoint that will trigger whenever 4 bytes of data are **written** to the address `0x14fdf4`.

```
ba w 4 0x14fdf4
```

**Note:** You have a very limited number of hardware breakpoints (usually only 4).

### 5. Managing Breakpoints

These commands let you see and manage all the breakpoints you've set.

| Command                   | Description                                             |
| ------------------------- | ------------------------------------------------------- |
| **`bl`** (Breakpoint List)  | Lists all breakpoints, their ID numbers, and their status. |
| **`bc <ID>`** (Breakpoint Clear) | Deletes the breakpoint with the specified ID.             |
| **`bd <ID>`** (Breakpoint Disable) | Disables the breakpoint with the specified ID. The breakpoint still exists but won't be triggered. |
| **`be <ID>`** (Breakpoint Enable) | Re-enables a disabled breakpoint.                      |

**Example:**

1.  List all breakpoints: `bl`
2.  Disable breakpoint with ID `0`: `bd 0`
3.  Delete breakpoint with ID `1`: `bc 1`

## Hardware vs software breakpoints

In WinDbg, and in debugging in general, there are two fundamental types of breakpoints: software breakpoints and hardware breakpoints. Understanding the difference is crucial for effective debugging.

### 1. Software Breakpoints (`bp`)

Software breakpoints are the "standard" breakpoints. They are implemented by the debugger by modifying the program's code in memory.

#### How They Work

1.  When you set a software breakpoint (e.g., `bp myprogram!main`), the debugger finds the memory address of that instruction.
2.  It saves the original instruction that was at that address.
3.  It overwrites the original instruction with a special single-byte instruction: `INT 3` (Interrupt 3), which has the opcode `0xCC`.
4.  When the CPU is executing the program and encounters the `0xCC` instruction, it triggers a special exception.
5.  The operating system catches this exception and passes it to the debugger.
6.  The debugger, now in control, does the following:
    -   Looks up the breakpoint to see why it stopped.
    -   Replaces the `0xCC` instruction with the original instruction it saved.
    -   Updates the user interface to show the current state.
    -   Waits for your next command (e.g., step, go).

#### Advantages

-   **Unlimited:** You can set a virtually unlimited number of software breakpoints.

#### Disadvantages

-   **Modifies Code:** Since they modify the program's code, they can't be set in read-only memory (like ROM).
-   **Detectable:** A program can detect that it's being debugged by scanning its own code for `0xCC` instructions. This is a common anti-debugging trick.
-   **Code Execution Only:** They can only break when code is executed. They cannot break when data is read from or written to.

### 2. Hardware Breakpoints (`ba`)

Hardware breakpoints, also known as "data breakpoints," are a feature of the CPU itself. They use special registers to monitor memory addresses.

#### How They Work

The CPU has a small number of "debug registers." When you set a hardware breakpoint, the debugger configures these registers with a memory address and a condition to watch for. [Hardware breakpoints](../../CPU/OS%20internals/Hardware%20breakpoints.md)

-   **`ba e <size> <address>`**: Break on **E**xecute. The CPU will trigger the debugger when it's about to execute an instruction at the specified address. The size must be 1.
-   **`ba w <size> <address>`**: Break on **W**rite. The CPU will trigger the debugger when the program writes to the specified memory address.
-   **`ba r <size> <address>`**: Break on **R**ead or **W**rite. The CPU will trigger the debugger when the program reads from or writes to the specified memory address.

When the specified memory access occurs, the CPU automatically triggers a debug exception, which passes control to the debugger. The program's code is not modified.

#### Advantages

-   **Don't Modify Code:** They do not alter the program's instructions, so they can be set on read-only memory and are much harder for a program to detect.
-   **Break on Data Access:** Their primary advantage is the ability to break when data is accessed (read or written). This is invaluable for finding memory corruption issues, such as buffer overflows.
-   **Break on Execution in Unmapped Memory:** A hardware execute breakpoint can be set on a memory address that isn't even mapped yet. This is useful for malware that dynamically loads or unpacks code.

#### Disadvantages

-   **Limited Number:** You only have a very small number of hardware breakpoints. Most x86/x64 CPUs provide only **four** debug registers, so you can only have four hardware breakpoints active at any one time.

### When to Set Hardware Breakpoints

There is an important consideration for when to set hardware breakpoints. Debug registers are part of a thread's context. When you first open an executable, WinDbg stops at a system-wide breakpoint before your program's threads are fully set up. If you set a hardware breakpoint here, it might be lost when the thread context is swapped in.

**Best Practice:**
1.  Start your program.
2.  Set a software breakpoint at the entry point (`bp $exentry`).
3.  Resume execution (`g`).
4.  When the software breakpoint at the entry point is hit, you can then reliably set your hardware breakpoints (`ba`).

### Summary: Software vs. Hardware Breakpoints

| Feature                          | Software Breakpoints (`bp`)                            | Hardware Breakpoints (`ba`)                                   |
| -------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------- |
| **How it Works**                 | Modifies code with `0xCC` (INT 3) instruction.          | Uses CPU debug registers to monitor memory.                   |
| **Number Available**             | Virtually unlimited.                                   | Very limited (usually 4).                                     |
| **Breaks on...**                 | Code Execution.                                        | Code Execution, Data Writes, Data Reads/Writes.               |
| **Modifies Target Memory?**      | Yes.                                                   | No.                                                           |
| **Use on Read-Only Memory?**     | No.                                                    | Yes.                                                          |
| **Detectable by Target?**        | Yes (by checking for `0xCC`).                          | Much harder to detect.                                        |
| **Primary Use Case**             | General purpose code debugging.                        | Finding memory corruption, debugging self-modifying code.     |
