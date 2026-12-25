**Table of Commands and Utilities**

| Command / Tool                     | Utility           | Purpose and Usage                                                                                                                                       |
| ---------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **readelf**                        | ELF Header Parser | Used to find the **entry point address** (e.g., `10c0`) where the loader redirects execution.                                                           |
| **objdump**                        | Disassembler      | Used with `-d -M intel` to inspect the assembly at the entry point (`_start`) and see the call to `__libc_start_main`.                                  |
| **nm**                             | Symbol Inspector  | Used to list **imported** and **exported** symbols (functions/globals) in a binary. Shows what a binary needs from libraries. `-D` dynamic symbols (imports and exports), `-a` all symbols. |
| **strace**                         | Syscall Tracer    | Demonstrates the lifecycle of a process from `execve` through `open`, `read`, `write`, and `exit`.                                                      |
| **man**                            | Documentation     | Used to look up the **calling convention** and documentation for system calls (e.g., `man syscalls`, `man open`).                                       |
| **kill**                           | Signal Sender     | Sends signals to processes by ID or name. Used to send `SIGSTOP` (19) or `SIGKILL` (9) which cannot be caught.                                          |
| **pgrep**                          | Process Finder    | Searches for processes by name and returns their **Process ID (PID)**.                                                                                  |
| **bg** **/** **fg** **/** **jobs** | Job Control       | Shell commands to manage background processes. `bg` resumes a stopped process in the background by sending `SIGCONT`.                                   |

--------------------------------------------------------------------------------

**Structured Summary of Process Execution Concepts**

**1. The Startup Sequence**

Execution does not begin directly at `main()`.

- **The Entry Point:** The ELF header points to an address (usually called **_start**). This is where the loader jumps after finishing its setup.
- **__libc_start_main****:** This library function is called by `_start`. It handles complex initialization (constructors, stack setup) and is responsible for finally calling the program's `main()` function.

**2. External Inputs: Arguments and Environment**

A program receives data from the outside world via two main arrays:

- **argv** **(Arguments):** Passed by the shell. `argv[0]` is typically the name of the command used to launch the program.
- **envp** **(Environment Variables):** A null-terminated list of "Key=Value" strings (e.g., `PATH`, `LANG`). These can drastically change program behavior, such as how `ls` sorts files based on the `LANG` variable.

**3. Symbols and Libraries**

- **Symbols:** These are names (like `printf` or `open`) used to link code to specific memory addresses.
- **Binding:** Historically, symbols were resolved "on-demand" (lazy binding), but for security and speed, modern systems typically resolve them at **load time**.
- **Imports/Exports:** A binary **imports** functions it needs from libraries and **exports** its own entry points (like `main` or `_start`).

**4. System Calls (The OS Interface)**

Every interaction with the physical world (files, network, screen) happens via **system calls**.

- **Wrappers:** C functions like `read()` are actually "wrappers" provided by `libc` that trigger the actual kernel syscall.
- **Syscall Numbers:** Each syscall has a unique number (e.g., `read` is 0, `write` is 1). You can bypass wrappers using the `syscall()` function in C.

**5. Signals (Asynchronous Communication)**

Signals are "pokes" from the OS or other processes.

- **Handlers:** Processes can define custom actions (handlers) for most signals (e.g., `SIGINT` on Ctrl+C).
- **Unstoppable Signals:** `SIGKILL` (9) and `SIGSTOP` (19) cannot be caught or ignored; they always terminate or stop the process.

![](../../Files/Attachments/Pasted%20image%2020260221173448.png)

**6. Shared Memory and Termination**

- **Communication:** Processes can share memory using **/dev/shm** (a memory-mapped file system) or `mmap` to communicate directly without syscalls like `read`/`write`.
- **Termination:** A process only dies if it receives an unhandled signal (like a `SIGSEGV`/Segfault) or calls the **exit** syscall.
- **Zombies:** After death, a process becomes a **zombie** until its parent "reaps" it using the `wait` syscall to collect its exit status.

- **Receiving an unhandled signal:** For example, a "segmentation fault" (segfault) is actually just signal 11. If the process hasn't installed a specific handler for that signal, it will terminate by default.
- **Calling the** **exit** **system call:** This is the standard way for a program to shut itself down intentionally.

The speaker also details what happens after a process "dies." It remains in a **"zombie state"** in the system's process table until its parent process "reaps" it. This reaping is done using the **wait** **system call**, which allows the parent to collect the exit status of the child. The speaker emphasizes the importance of this step, noting that if processes are not reaped, the system could eventually run out of available process IDs.

--------------------------------------------------------------------------------

**Detailed Examples and Inner Workings**

**Overriding** **__libc_start_main**

The speaker demonstrates that because `__libc_start_main` is just a library function, it can be hijacked using **LD_PRELOAD**.

- **How it works:** By writing a custom shared library that defines `__libc_start_main`, you can intercept the very first moments of a program's execution. In the example, the custom function prints "hello" and then manually calls the function pointer to `main`, proving that you can override even the most "base" functionality of a Linux process.

**The Signal Catcher**

To show the power of signals, the speaker writes a program that loops through all possible signal numbers and registers a handler for each.

- **Inner Workings:** When you try to hit `Ctrl+C` (`SIGINT`) or `Ctrl+Z` (`SIGTSTP`), the program catches them and prints "got signal," refusing to quit.
- **The Solution:** The only way to stop it is sending **SIGKILL** **(9)** via the `kill` command in another terminal, because the kernel handles `SIGKILL` directly and does not allow the process to intercept it.

**The** **alarm** **and Blocking Calls**

The speaker uses the **alarm(3)** syscall to send a `SIGALRM` (14) to his own process after 3 seconds.

- **Inner Workings:** He shows that signals can break a process out of "blocking" situations. If a program is `sleep()`ing, the arrival of the alarm signal wakes it up immediately to run the handler.

**Manual Syscalls in C**

To demonstrate what happens under the hood of `libc`, the speaker modifies `cat.c` to use **syscall(0, ...)** instead of **read()**.

- **Inner Workings:** This proves that the word "read" is just a name for human convenience; the kernel only cares about the **syscall number 0**. Using `strace`, he shows that the resulting behavior is identical, which is a foundational concept for writing shellcode.
