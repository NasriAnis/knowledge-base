## Kernel stack

1. what does rdmsr say whether your system has XD/NX enabled.
2. While broken in the kernel debugger run "!pte rsp". is the kernel stack non executable ?
---
first :

```
rdmsr 0xC0000080
```

to look at bit 11. if set NX is enabled.

second :

```
!pte rsp
```

and we can have a look at different pages it NX is set or not.

## User space stack

### Lab Instructions

1. Open `notepad.exe` in your _Debuggee_ VM
2. On the Debugger VM, in WinDbg, run `!process 0 0 notepad.exe`. This will give you the minimal information about the notepad process. Note the address listed for PROCESS (really an `nt!_EPROCESS` structure).
3. Run `.process /i /p <PROCESS address>`, then hit `g`. The debugger should briefly run before re-breaking in the process context of notepad.exe.
4. Run `.reload /f` to download symbols for userspace modules.
5. Run `!process -1 0xf`. This will use the more verbose flags (0xf), to print out information about the current process (-1), including per-thread stack backtraces.
6. Search for a thread backtrace with “notepad” in the name of a return address. The first column will be the stack address where the return address is stored, and the second column will be the return address itself.
7. Run `!pte <notepad stack address>`.
8. Run `!pte <notepad return address>`.

### Lab Questions

1. Is the userspace stack executable according to the page table information?
2. Is the code-to-return-to executable according to the page table information?
3. How ’bout that kernel debugging capability to debug userspace processes too? Pretty cool right? :)
---
we first open notpadd on the debugee VM then in windbg:

```
!process 0 0 notepad.exe
```

![](../../Files/Attachments/Pasted%20image%2020260130060329.png)

now we do 

```
.process /i /p <PROCESS address>
```

i stands for invasive so we force to look at that process

![](../../Files/Attachments/Pasted%20image%2020260130060452.png)

then 

```
.reload /f
```

reload kernel symbols etc so in the context of this notepadd process we get the symbols fr this userspace process.

then 

```
!process -1 0xf
```

then we search for notpadd when it finishes.

![](../../Files/Attachments/Pasted%20image%2020260130060742.png)

the first column is the child-stack pointer and the second is the Retaddr. so we want to find out if the page table above the stack and the code address are they executable

then 

![](../../Files/Attachments/Pasted%20image%2020260130061023.png)

by running these we can process and see if it is or not, the code is executable, the stack is only readable.

#lab
