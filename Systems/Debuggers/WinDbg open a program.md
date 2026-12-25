# WinDbg: Loading and Analyzing Binaries

WinDbg is a powerful debugger for Windows. This guide covers the essential first step: loading a program (a "binary" or "executable") for analysis.

## 1. Opening an Executable

You can start a new debugging session by either launching an executable or attaching to a process that is already running.

### From the GUI (Graphical User Interface)

This is the most straightforward method for starting a new process.

1.  Go to **File -> Open Executable**.
2.  Navigate to the `.exe` file you want to analyze.
3.  Click **Open**.

*Keyboard Shortcut:* `Ctrl + E`

### From the Command Line

You can launch WinDbg and open an executable simultaneously from your terminal (like PowerShell or CMD).

```bash
windbg.exe <path_to_executable> [arguments_for_executable]
```

-   `<path_to_executable>`: The full path to the program you want to debug.
-   `[arguments_for_executable]` (Optional): Any command-line arguments the program needs.

**Example:**

```bash
windbg.exe C:\Windows\System32\notepad.exe "C:\Users\User\Desktop\My Notes.txt"
```

## 2. Attaching to a Running Process

Sometimes, you need to debug a program that is already running. For this, you "attach" the debugger to the process.

### From the GUI

1.  Go to **File -> Attach to Process**.
2.  A list of running processes will appear.
3.  Select the process you want to debug by its Process ID (PID) or name.
4.  Click **Attach**.

*Keyboard Shortcut:* `F6`

### From the Command Line

You can attach to a process by its process ID (PID) using the `-p` flag or by its name using the `-pn` flag.

**Attach by Process ID (PID):**

```bash
windbg.exe -p <PID>
```

**Attach by Process Name:**

```bash
windbg.exe -pn <process_name.exe>
```

**Example:**

```bash
# Attaching to a process with PID 1234
windbg.exe -p 1234

# Attaching to notepad.exe
windbg.exe -pn notepad.exe
```

## 3. Symbol Paths

Symbols (`.pdb` files) are crucial for effective debugging. They map the compiled code back to your original source code (function names, variables, etc.). Without symbols, you'll only see memory addresses.

WinDbg needs to know where to find the symbols for your target program and for the Windows operating system itself.

### Setting the Symbol Path

You can set the symbol path for the current debugging session using the `.sympath` command. It's highly recommended to set up a local cache for symbols to speed up future sessions.

A common practice is to use Microsoft's public symbol server.

```
.sympath srv*C:\symbols*https://msdl.microsoft.com/download/symbols
```

-   `srv*`: Specifies a symbol server.
-   `C:\symbols`: The local directory where symbols will be cached.
-   `https://msdl.microsoft.com/download/symbols`: The URL of Microsoft's symbol server.

You can then reload the symbols with `.reload`.

```
.reload
```

## 4. Stopping the Debugging Session

When you're finished debugging, you need to stop the session.

| Method                 | Command / Action                               | Shortcut    | Description                                                                                                     |
| ---------------------- | ---------------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------- |
| **Quit**               | `q`                                            |             | Quits the debugging session and terminates the target process if it was started by the debugger.              |
| **Detach**             | `.detach`                                      |             | Detaches the debugger from the target process, allowing the process to continue running.                      |
| **Stop Debugging**     | `Menu Bar -> Debug -> Stop Debugging`          | `Shift + F5`| Stops the debugging session. Same as `q`.                                                                     |
| **Restart**            | `.restart`                                     | `Ctrl+Shift+F5` | Restarts the target application.                                                                                |

---
**Next Steps:** Once you have loaded a binary, the next step is often to start execution and set breakpoints to pause the program at interesting points.
