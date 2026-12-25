Processor operating modes are different privilege levels and execution states that control how the CPU accesses system resources, primarily separating the highly privileged OS kernel (Kernel Mode) from less privileged user applications (User Mode) to ensure system stability and security, with other modes like Supervisor Mode, Interrupt Modes (IRQ/FIQ), and specialized modes (Virtual Real, Long Mode) for specific tasks or legacy support.

Key Modes
- **Kernel Mode / System Mode / Supervisor Mode**: The most privileged mode, giving the OS core (kernel) unrestricted access to all hardware, memory, and instructions.
- **User Mode**: The least privileged mode, where applications run with restricted access. They must request kernel services (system calls) for hardware access, acting as a protective barrier.
- **Interrupt Modes (IRQ/FIQ)** (ARM): Special modes for handling external hardware interrupts (IRQ) and faster, more urgent interrupts (FIQ).
- **Abort Mode / Undefined Mode** (ARM): Modes entered when errors occur, like accessing invalid memory or executing unimplemented instructions, for handling exceptions.

Why They Matter
- **Security & Stability**: Prevents user programs from crashing the entire system or interfering with each other.
- **Resource Management**: Allows the OS to control and allocate hardware resources efficiently.
- **Performance**: Some modes (like Turbo Mode in gaming PCs) balance power and speed, while low-power modes (Wait, Sleep) conserve energy.

sites : [wikipedia](https://en.wikipedia.org/wiki/CPU_modes)
	[ost2](https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1/block-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1+type@sequential+block@81239ef3619e4c45b7d559c7b261303a/block-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1+type@vertical+block@aff8e6f95dec4d6bb98502b0fde6923d)

## Intel

![Pasted image 20260107163518](../../Files/Attachments/Pasted%20image%2020260107163518.png)

### Intel Examples
##### Real Mode: 
- The original 16-bit mode for early PCs, with limited memory access.
- The processor is placed in real address mode following power up or reset so everything starts in real mode (its the bios job to get you out the real mode to a more better mode). covered in Arch4001
- No privilege ring everything run in the same space that what makes it very unreliable cause a lot of processes can scramble and crash everything, no virtual memory.
- DOS runs in Real mode (**a family of disk-based operating systems for IBM PC compatible computers**. The DOS family primarily consists of IBM PC DOS and a rebranded version, Microsoft's MS-DOS, both of which were introduced in 1981)
##### `SMI#`
System management interrupt.
##### System management mode
Execution mode, isolated mode invoked by the SMI# is activated or an SMI is received from the advanced programmable interrupt controller (APIC).

Have a capability for self protection, the code that executes in this  system management ram system management mode it can protect itself even from the most powerful and privileged OS or hypervisors, couldn't be messed up like power management transparently mode of a hard specific thing.

covered in arch4001
##### Protected mode
if set some particular bit PE = 1 from real mode we find ourselves in Protected mode.

![Pasted image 20260107165901](../../Files/Attachments/Pasted%20image%2020260107165901.png)

Virtual-8086 is just for backward compatibility, it add support for virtual memory and privilege rings. (isolate the kernel from user space)

modern OSes operates at PM.
##### `IA-32e` mode
from protected mode if we set some bits LME=1, CR0.PG=1 we find ourselves in this mode.

actual 64bit mode, called long mode by AMD or intel 64, x86-64

simplifying this 
![Pasted image 20260107170618](../../Files/Attachments/Pasted%20image%2020260107170618.png)

and we get
![Pasted image 20260107170726](../../Files/Attachments/Pasted%20image%2020260107170726.png)

## AMD

![Pasted image 20260107170833](../../Files/Attachments/Pasted%20image%2020260107170833.png)

simplified
![Pasted image 20260107170901](../../Files/Attachments/Pasted%20image%2020260107170901.png)
