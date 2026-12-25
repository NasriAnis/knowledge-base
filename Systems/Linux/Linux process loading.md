video : https://www.youtube.com/watch?v=kUMCAzSOY-o&list=PL-ymxv0nOtqqQ4NR1JnbWoHNm0Q8EspO1&t=473s

This guide provides a comprehensive overview of Linux process loading, including a detailed table of commands used in the sources and a structured summary of the core concepts.

### Table of Commands and Utilities

The following table details the commands and utilities demonstrated in the source material for understanding and manipulating process loading.

|Command|Utility|Purpose and Usage|
|:--|:--|:--|
|**`cat`**|Data Reader|Used as a primary example of a program that reads data from a source and outputs it to standard output.|
|**`gcc`**|Compiler|Used to compile C source code (like `cat.c`) into executable binaries or shared libraries (`.so`).|
|**`chmod`**|Permission Manager|Essential for setting the "executable" bit on scripts or binaries to allow the kernel to load them.|
|**`echo`**|Text Output|Used to demonstrate how interpreters (like the shebang) pass arguments to programs.|
|**`patchelf`**|ELF Modifier|A utility to change the ELF interpreter path or the search path (`rpath`) for libraries within a binary.|
|**`man`**|Documentation|Used to reference the manual for `execve` to understand error codes like `ENOENT` during loading failures.|
|**`ldd`**|Dependency Viewer|Prints the shared library dependencies of a program, including the required interpreter.|
|**`strace`**|System Call Tracer|Tracks and displays every system call (e.g., `execve`, `open`, `read`) a program makes during execution.|

---

### Structured Summary of Linux Process Loading

The process of turning a file on disk into a running process involves several complex steps managed by the Linux kernel and the program loader.

#### 1. Definition of a Process

A **process** is an individual program in execution. Every process contains:

- **Attributes:** Such as the process state (running, stopped), priority for scheduling, and its lineage (parent, child, and sibling relationships).
- **Resources:** Shared resources like files, pipes (stdin/stdout), and network sockets.
- **Memory Space:** Its own isolated virtual memory space for loading libraries and scratch data.
- **Security Context:** Information regarding user IDs, groups, and specific "capabilities".

**Libc** (the standard C library) is a fundamental component of the Linux environment. According to the sources, it is a library filled with **helper functions** that are used by—and linked into—almost every process on a Linux system.

#### 2. Process Creation (Mitosis)

In Linux, processes propagate through a method similar to **mitosis**.

- An existing process (the parent) uses the **`fork`** or **`clone`** system call to create an exact copy of itself (the child).
- The child process then typically uses the **`execve`** system call to replace its own memory and code with a new program, such as `/bin/cat`.

#### 3. The Kernel's Loading Logic

When `execve` is called, the kernel examines the beginning of the file to determine how to execute it:

- **The Shebang (`#!`):** If the file starts with these bytes, the kernel treats it as a script. It extracts the specified interpreter (e.g., `/bin/sh`) and runs that interpreter with the script as an argument.
- **`binfmt_misc`:** This kernel subsystem allows for the execution of arbitrary formats (like Java JAR files or cross-architecture binaries via QEMU) by matching "magic numbers" at the start of the file.
- **ELF (Executable and Linkable Format):** This is the standard binary format.
    - **Statically linked** ELF files are loaded directly by the kernel.
    - **Dynamically linked** ELF files require an **interpreter** (also known as the **loader**, typically `ld-linux.so`) to be loaded first to handle dependencies.

#### 4. Shared Library Resolution

For dynamic binaries, the loader must locate and load required libraries (like `libc`) using a specific search order:

1. **`LD_PRELOAD`:** Environment variable specifying libraries to load first, often used to override functions.
2. **`LD_LIBRARY_PATH`:** An environment variable providing additional search directories.
3. **DT_RUNPATH:** Search path hard-coded in the binary's ELF headers. (The older **DT_RPATH** is searched *before* `LD_LIBRARY_PATH`, and is ignored if DT_RUNPATH exists.)
4. **System Config:** The system-wide configuration found in `/etc/ld.so.conf` and standard directories like `/lib` and `/usr/lib`.

#### 5. Virtual Memory and Initialization

Every process operates in its own **virtual memory space**, which isolates it from other processes for security.

- This space includes the binary code, loaded libraries, the **stack** (for local variables), and the **heap** (for dynamic memory allocation). The whole space can be looked at `/proc/self/maps`.
- Before the program's `main()` function executes, the loader runs **constructors**. These are specialized functions (often defined with `__attribute__((constructor))`) used to initialize libraries or the environment before the main logic begins.

---
The primary example demonstrated in the sources involves replacing the standard `cat` utility with a custom version to observe how the Linux kernel and the dynamic loader handle process execution and library hijacking.

### **1. The Base Example: A Custom `cat` Program**

The speaker starts by writing a simplified six-line replacement for `bin/cat` in C to track execution easily. This program opens a file (or uses standard input) and continuously reads and writes data to standard output.

- **Compilation:** The source is compiled into a dynamically linked ELF binary using `gcc`.
- **Inner Workings:** When you run this program, the shell uses **`fork`** (or `clone`) to create a child process and **`execve`** to replace that child with the `cat` binary. Because it is a **dynamically linked ELF**, the kernel does not jump straight to the program; instead, it identifies the **interpreter** (the loader, e.g., `/lib64/ld-linux-x86-64.so.2`) specified in the ELF headers and loads _that_ first.

### **2. The Hijacking Example: `LD_PRELOAD`**

To demonstrate how libraries are loaded and how they can be manipulated, the speaker creates a "preload" library to hijack the `read` function.

**The Setup:**

1. **`preload.c`:** A C file containing a custom `read` function. Instead of reading from a file, this function simply writes "pawned" into the buffer and returns the size written.
2. **The Constructor:** He adds a function with **`__attribute__((constructor))`** that prints "haha".
3. **Compilation:** He compiles this as a **shared library** (`.so`) using `gcc -shared`.

**Execution and Results:**

- **The Command:** `LD_PRELOAD=./preload.so ./cat cat.c`.
- **The Outcome:** Instead of seeing the contents of `cat.c`, the terminal prints "haha" (from the constructor) followed by "pawned" over and over again.

### **Inner Workings of the Hijack**

The reason this works lies in the **loading order** of the dynamic interpreter:

- **Library Search Order:** When the interpreter initializes the process, it looks for libraries in a specific sequence. **`LD_PRELOAD`** is at the very top of this list.
- **Symbol Overriding:** Because `preload.so` is loaded **before** the standard C library (`libc`), the dynamic loader links the `read` call in the `cat` program to the version in `preload.so` rather than the real `read` in `libc`.
- **Constructors:** The code marked as a constructor runs **before `main()`** begins. This allows an attacker or debugger to execute arbitrary code the moment the library is mapped into the process's memory.
- **Virtual Memory:** You can see these components in the process's memory space by checking `/proc/self/maps`. This reveals the randomized addresses where the binary, the loader, and the preloaded library are mapped.

### **Observation via `strace`**

The speaker uses **`strace -E LD_PRELOAD=./preload.so ./cat cat.c`** to prove these inner workings.

- `strace` shows the **`execve`** call starting the process.
- It confirms that the interpreter opens `preload.so` and loads it into memory **before** it even looks for `libc`.
- It shows the environment variable count increasing from 56 to 57, confirming the inclusion of the `LD_PRELOAD` instruction.
