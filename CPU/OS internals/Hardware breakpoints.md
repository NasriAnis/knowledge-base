Hardware breakpoints are more flexible than software ones, and can be set to trigger when memory is read or written not just executed.

only 4 hardware breakpoints can be set that comes from hardware debug registers.

- DR0-3 = breakpoint linear address registers
- DR4-5 = reserved unused
- DR6 = debug status register
- DR7 = debug control register

accessing the debug registers requires CPL == 0
- mov DR, r64 and mov r64, DR

![](../../Files/Attachments/Pasted%20image%2020260131054718.png)

## DR7 debug register
![](../../Files/Attachments/Pasted%20image%2020260131054857.png)

L0-3 (local breakpoint enable) flags : enables the DR0-3 breakpoint. these flags are cleared on task switches to ensure that they do not fire when dealing with a different task. (but not really relevant since no one uses intel tasks anymore)

these flags enables the DR0-3 each flag it corresponding register number.

G0-3 (global breakpoint enable) flags : enables the DR0-3 breakpoint. Does not get cleared on task switch, which is what makes it global. (since no one uses task switches local and global are the same)

LE & GE (local and global exact breakpoint enable) flags : not supported on x86-64 processors.

GD (general detect) flag : if set to 1 causes a debug exception (#DB, IDT[1]) prior to MOV instructions that access the debug registers. The flag is cleared when the actual exception occurs, so that the handler can access the debug register as needed, this can server as a way of stopping other code from modifying the DRs

the R/W0-3 are interpreted as follow:
- 00 = break on instruction execution only
- 01 = break on data writes only
- if (CR4.DE == 1) then 10 = break on I/O reads or writes
- if (CR4.DE == 0) then 10 = Undefined
- 11 = Break on data reads or writes

LEN0-3 bits specify what size the address stored in the DR0-3 registers should be treated as:
- 00 = 1 byte
- 01 = 2 bytes
- 10 = 8 bytes (on x86-64 systems only)
- 11 = 4 bytes

while you might set a 1 byte size for an address pointing at the first byte of an instruction, on a break on execute, you might want to set a 4 byte breakpoint in writes to a memory location you know to be a DWORD, the size matter a lot on breaks on reads or breaks on writes if you specify break on write and an asm instu writes two byte it will not stop.
## DR6 status register
![](../../Files/Attachments/Pasted%20image%2020260131060729.png)

B0-3 (breakpoint condition detected) flags : when the b{0, 1, 2, 3} bit is set. it means that the {0th, 1st, 2nd, 3rd} condition specified in DR7 has been satisfied.

the bits are set even if the DR7 says that condition is currently disabled i.e debugger needs to crosscheck these bits against whether it currently should care.

DB (debug register access detected) flag : indicates that the next instruction will try to access the debug registers, this flag only enabled if GD (general detect) flag in DR7 is set. thus this signals if someone else was trying to access the debug registers.

BS (single step) flag : if set the debug exception was triggered by single-step execution mode (talked about later)
## WinDbg hardware breakpoints

• Hardware Breakpoint = *ba* (break-on-access) 
  rather than *bp*. Access can be read/write/execute 
  or port IO. Below is a simplified form of the 
  command

• **ba** *Access Size Address*
  • *Access*
    • r = read/write
    • w = write
    • e = execute
    • i = I/O port
  • *Size*. Width of data over which you want the breakpoint 
    to have effect. Must be 1 for access = e, but can be 1, 
    2, 4, or 8 for other types
  • *Address*. Where you want the breakpoint to be 
    targeted

## Resume Flag (RF)

from [Interrupts and exceptions](Interrupts%20and%20exceptions.md) we had interrupt from hardware and instruction and exceptions which had three modes fault, trap, and abort. look at the table.
##### What happens when a hardware breakpoint fires ?
- it fires `IDT[1]` a debug exception (#DB)
- when it is an execute breakpoint or general detect (someone trying to access debug regs, GD bit trying to write to debug registers) its a fault
- for other cases (break on read, break on write/read, break on IO) its a trap

that means if it was a break on write, the data is overwritten before the exception is generated. A handler which wants to show the before and after is responsible for keeping as copy of the before value.

instructions breakpoints are actually detected before the instruction executes. therefore if the handler doesn't remove the breakpoint and it just returned the same exception would be raised over and over. This is where the Resume Flag RF comes into play so the hardware breakpoint doesn't refire itself every single time.

![](../../Files/Attachments/Pasted%20image%2020260131064003.png)
### Resume Flag
When the RF is set the processor then ignores the instruction breakpoints for the duration of the next instruction. the processor then automatically clears this flag after the instruction returned to has been successfully executed.

to set the flag, a debug interrupt handler must manipulate the RFLAGS stored on the stack and then use IRETQ (POPFDQ does not transfer RF from the stack into RFLAGS) under any circumstances.

![](../../Files/Attachments/Pasted%20image%2020260131064500.png)
the RF is never set on any sort of conditions having to do with the POPF.

## Lab

https://www.youtube.com/watch?v=Q-Z-vnaZ04g
https://www.youtube.com/watch?v=G5VcIFed9kA
