As we know a program is a bunch of instructions hat run and take the CPU registers and stack as place to hold value make calculus etc, it is not possible for a program like this to talk directly to the hardware and tell it what to do, for that the program need to pass throughout the kernel using syscalls.

## How the kernel tracks a process

As we saw in order for as program to access the hardware it uses syscalls some example are :
```
int read(int fd, void *buff, size_t count);
int open(char *pathname, int flags, mode_t mode);
```

there read is a syscall that takes arguments and read data from a file.

the return value of open for example is a [file descriptor](https://en.wikipedia.org/wiki/File_descriptor), more info in [File descriptors](File%20descriptors.md).

The kernel manages the state, as we saw the system calls that goes out and perform something and returns a file descriptor as we saw, and maybe we will need to for example if it was an open read from the file using the same number. this thing of going to somewhere do the execution of the syscall etc are managed by the kernel.

the kernel stores the state before doing anything and this to return back, the state is saved by processes :

![](../../Files/Attachments/Pasted%20image%2020260128115446.png)

the kernel keeps track of everything, page of memories the program is using, libraries, where the stack is (more info in arch2001 folder) 

its like a program is executing and suddenly another one should be executing stopping the one that was executing and saving the process etc etc. swapping states

in Linux the blob of data that manages all of the states etc is called `struct task_struct`

in the Linux kernel source code is the global variable `current` that keeps track of the current executing process, the processes are saved in kernel memory [Canonical addresses](../../CPU/OS%20internals/Canonical%20addresses.md)

so a Linux process is saved data in the kernel memory and when syscalls are called this memory is manipulated.

We previously saw how to call syscalls in : [Linux syscalls](Linux%20syscalls.md), and when a syscall is called the program flows goes to the kernel control code to execute in it (the kernel is a library of code) and do what the syscall requested and things are done in the process table a file descriptor is added with the requested thing from the syscall, when the flow returns to the program the file descriptor is saved inside RAX that is the result of the system call.

the number saved in RAX can be used a multitude of time since the kernel registered it in the process table saved in kernel memory.
