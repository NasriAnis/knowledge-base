Some tools :
- [https://www.vergiliusproject.com/](https://www.vergiliusproject.com/) : Windows versions with tables of structures etc
- [https://github.com/reactos/reactos](https://github.com/reactos/reactos) : Find approximate representation of undocumented structures

#### Windows APIs : (similar to `libc` on Linux)

Think of those as function you can call from a program and used to do things in the OS some examples are listed below, Kernel and user mode has both different APIs of course depending on the privilege level :

- [https://docs.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilea](https://docs.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilea)
- [https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-ntcreatefile](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-ntcreatefile)
- [https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-zwcreatefile](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-zwcreatefile)
- [https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-exallocatepoolwithtag](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/wdm/nf-wdm-exallocatepoolwithtag)
- [https://docs.microsoft.com/en-us/windows/win32/procthread/child-processes](https://docs.microsoft.com/en-us/windows/win32/procthread/child-processes)

Windows API are documented functions callable from user mode like `CreateFile` that wraps a bunch of checks in user land that will then call a syscall wrapper (native API undocumented) like `NTCreateFile` this function will call the syscall and then context switch to kernel mode. In the kernel side we will have the same syscall name (if we have an NTxxx in user mode we will have an NTxxx in kernel mode) . The kernel also has a ZwXxx version. `Nt` functions check the parameters when the call comes from user mode. `Zw` functions are for kernel code: they mark the call as coming from kernel mode, so those checks are skipped. 

think of kernel API as some part implemented in user mode and others in kernel mode.

#### Processes :

The kernel keeps track of processes using a `_EPROCESS` structure.

the process has : 
- A virtual address space
- An executable program
- A list of open handles to system objects
- An access token
- A unique identifier called the process ID
- At least one thread of execution

What is the user world exactly :

The user mode world is largely just a shadow of kernel structures.

Process explorer is a tool to view different processes.

#### Threads :

Tracked by the kernel using the `_ETHREAD` structure, a thread is always associated with a process and have two stacks for User mode and Kernel mode, So a thread can be executing in either user mode or kernel mode at any given time.

A private user mode storage area called the TLS (Thread-Local-Storage) Specific to a given thread (not shared).

#### Blogs/papers:

- [https://msrc-blog.microsoft.com/2018/03/23/kva-shadow-mitigating-meltdown-on-windows/](https://msrc-blog.microsoft.com/2018/03/23/kva-shadow-mitigating-meltdown-on-windows/)
- [https://www.2brightsparks.com/resources/articles/understanding-windows-sessions.pdf](https://www.2brightsparks.com/resources/articles/understanding-windows-sessions.pdf)
- [https://web.archive.org/web/20160314074554/https://labs.mwrinfosecurity.com/blog/windows-8-kernel-memory-protections-bypass/](https://web.archive.org/web/20160314074554/https://labs.mwrinfosecurity.com/blog/windows-8-kernel-memory-protections-bypass/)

#### Structure definitions:

- [https://www.vergiliusproject.com/kernels/x64/Windows%2010%20%7C%202016/1809%20Redstone%205%20(October%20Update%29/_EPROCESS](https://www.vergiliusproject.com/kernels/x64/Windows%2010%20%7C%202016/1809%20Redstone%205%20\(October%20Update%29/_EPROCESS)
- [https://www.vergiliusproject.com/kernels/x64/Windows%2010%20%7C%202016/1809%20Redstone%205%20(October%20Update%29/_ETHREAD](https://www.vergiliusproject.com/kernels/x64/Windows%2010%20%7C%202016/1809%20Redstone%205%20\(October%20Update%29/_ETHREAD)
- [https://www.vergiliusproject.com/kernels/x64/Windows%2010%20%7C%202016/1809%20Redstone%205%20(October%20Update%29/_FILE_OBJECT](https://www.vergiliusproject.com/kernels/x64/Windows%2010%20%7C%202016/1809%20Redstone%205%20\(October%20Update%29/_FILE_OBJECT)

#### Function definitions:

- [https://doxygen.reactos.org/d3/d29/oblife_8c_source.html](https://doxygen.reactos.org/d3/d29/oblife_8c_source.html)
- [https://doxygen.reactos.org/d4/df6/obhandle_8c_source.html](https://doxygen.reactos.org/d4/df6/obhandle_8c_source.html)

Tools : VMMAP
