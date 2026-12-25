The tool used to trace `syscalls` is the `strace` that use functionality of the Linux operating system to introspect and record every system call that the program invokes, and its result.

```
hacker@dojo:~$ strace /tmp/your-program
execve("/tmp/your-program", ["/tmp/your-program"], 0x7ffd48ae28b0 /* 53 vars */) = 0 
exit(42) = ? 
+++ exited with 42 +++ 
hacker@dojo:~$
```

The syntax used here for output is `system_call(parameter, parameter, parameter, ...)`. This syntax is borrowed from a programming language called C.

In the final line, you can see the result of `exit(42)`, which is that the program exits with an exit code of `42`.

 the `alarm` system call (syscall number 37!) will set a timer in the operating system, and when that many seconds pass, Linux will terminate the program. The point of `alarm` is to, e.g., kill the program when it's frozen, but in this case, we'll use `alarm` to practice our `strace` snooping.
