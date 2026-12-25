topics :
- interactions between user land and kernel land
- how the syscalls are called
- executive and kernel components

View :

![](../../Files/Attachments/Pasted%20image%2020260315061016.png)

User mode programs like User app or Service process end up calling system DLLs (like ntdll.dll) to cross over to the kernel through syscalls.

The main interface used to interact with from U_land called executive layer (like e_xxx e stands for executive) and it is the high level.

The kernel itself deals with a lower level side of things cause its more interested in MeM Management, scheduling. so it deals with more simplified structures (like k_xxx k stands for kernel).

Typically and E process would typically have a K process corresponding structure as first member, as an example `_ETHREAD` would have `_KTHREAD`

So the same object can be used from the executive part or the kernel part (the kernel part ignores the complexity of the eprocess part).

So the executive layer actually abstract things like access to the device drivers etc

### System Processes
on windows there is always a bunch of default processes :

- System (kernel threads)
- Session manager (smss.exe)
- Local session manager(lsm.exe)
- Client server runtime (csrss.exe)
- Windows initialization (wininit.exe)
- Logon process (winlogon.exe)
- Service control manager (services.exe)
- Local security authority server (lsass.exe)
- Service hosting (svchost.exe)

### NTDLL.DLL
Same as `libc` on `linux`, special system support library. Most of it is an abstraction of the access to syscalls since Microsoft syscalls often change (this is why it is better to call the `winAPI` documented in `MSDN`).

`NTDLL` is implementing the syscall themselves starting with NT. Typically the called functions are from other `DLLs` like `user32.dll`or `kernel32.dll`.

`NTDLL` on top of implementing the system calls is also responsible for managing the heap e.g `RTLFreeHeap()`, general runtime support `RTLInitUnicodeString()` and also contains a lot of C run-times functions like `memcpy`.

### IO processing

![](../../Files/Attachments/Pasted%20image%2020260315064429.png)

### Executive
its not always important to know if you are reversing k part or u part, but its always better to be aware that the two exists. 

Think of the executive layer as the part that manages the processes the threads the system configurations or the I/O, and the kernel layer is abstracting the hardware layer.

### HAL Hardware Abstraction Layer
Every computer has a specific hardware e.g PCI bus and they need to be abstracted.

### Win32k.sys
This is the main driver for handling all the windowing functionality when interacting with the desktop.

This is the most complicated part of the windows kernel. (most vulnerable)

### Win message processing
e.g : trying to interact with the windows subsystem for instance `win32k` driver.

![](../../Files/Attachments/Pasted%20image%2020260315065257.png)

this is by doing some windowing functionalities.


- [https://www.andreafortuna.org/2017/06/15/standard-windows-processes-a-brief-reference/](https://www.andreafortuna.org/2017/06/15/standard-windows-processes-a-brief-reference/)
- [https://en.wikipedia.org/wiki/Native_API](https://en.wikipedia.org/wiki/Native_API)
- [https://docs.microsoft.com/en-us/windows-hardware/drivers/kernel/using-nt-and-zw-versions-of-the-native-system-services-routines?redirectedfrom=MSDN](https://docs.microsoft.com/en-us/windows-hardware/drivers/kernel/using-nt-and-zw-versions-of-the-native-system-services-routines?redirectedfrom=MSDN)
- [https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-rtlfreeheap](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-rtlfreeheap)
- [https://docs.microsoft.com/en-us/windows/win32/api/winternl/nf-winternl-rtlinitunicodestring](https://docs.microsoft.com/en-us/windows/win32/api/winternl/nf-winternl-rtlinitunicodestring)
- [https://docs.microsoft.com/en-us/cpp/c-runtime-library/reference/memcpy-wmemcpy?view=vs-2019](https://docs.microsoft.com/en-us/cpp/c-runtime-library/reference/memcpy-wmemcpy?view=vs-2019)
- [https://improsec.com/tech-blog/win32k-system-call-filtering-deep-dive](https://improsec.com/tech-blog/win32k-system-call-filtering-deep-dive)
- [Syscalls on Windows](https://alice.climent-pommeret.red/posts/a-syscall-journey-in-the-windows-kernel/)
- Uninitialized Data Access (UDA): [CVE-2019-1458](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Vulns1002_C-family+2023_v1/courseware/7a2c1bb1713c4a46acb45f912079a3b0/9aa789fb92f443f6bdfac29d501db752/6?activate_block_id=block-v1:OpenSecurityTraining2%2bVulns1002_C-family%2b2023_v1%2btype@vertical%2bblock@887f24bbd3ca4e7e9a4c8434b45ee936)
- Use-after-free (UAF): [CVE-2021-1732 & CVE-2022-21882](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Vulns1002_C-family+2023_v1/courseware/3ee2c406a68f483f927dc31853aadbdb/39fc3de43db546eeb7a1623a35bd6d89/2?activate_block_id=block-v1:OpenSecurityTraining2%2bVulns1002_C-family%2b2023_v1%2btype@vertical%2bblock@57064d1b5eaa40d1a3284944141cba1d)
