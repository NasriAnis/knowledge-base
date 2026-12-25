![Pasted image 20260114060911](../../Files/Attachments/Pasted%20image%2020260114060911.png)

from the manual:
- interrupts and exceptions are events that indicate that a condition exists somewhere in the system, the processor, or within the currently executing program or ask that requires the attention of a processor
- when an interrupt is received or an exception is detected the currently running procedure or task is suspended while the processor executes an interrupts or exception handler. When execution of the handler is complete the processor resumes execution of the interrupted procedure or task
- the processor received interrupts from two sources : external (hardware generated) / software
### what is the difference between interrupt and exception
both are conditions that require interrupting, jumping somewhere and handling it.

exception typically indicate error conditions, whereas interrupts typically indicate events from external hardware (like pressing a key)

going through an interrupt gate clears the interrupt flag so we do not enter a loop, a trap gate does not
#### Exceptions categories
- fault : recoverable because the RIP that points to the faulting instruction is pushed onto the stack, and then return
- trap : recoverable and the RIP is pointing to the instru after the instru that caused the exception 
- abort : unrecoverable because it may not be able to save the RIP where abort occurred
#### Saving state
when these occurs the processor needs to save some states jump to something and return to it if it can recover, the hardware save enough space just to resume the execution of what was occurring (responsibility of an exception or interrupt handler) to save and get back to a state 
#### 32 bit behavior
![Pasted image 20260114062804](../../Files/Attachments/Pasted%20image%2020260114062804.png)
for example (with privilege level change) you are running in user space and an interrupt occurs because a network packet arrives and its going to transition into the kernel because it is the one responsible for handling kernel driver that talks to a network peace of hardware
#### 64 bit
its not conditional if you have a level privilege change, the error code is saved if it takes it not always.
![Pasted image 20260114063149](../../Files/Attachments/Pasted%20image%2020260114063149.png)
### int and iret
when an interrupt occur information are pushed onto the stack as we saw above the `IRET` interrupt return instruction pops it back off into the relevant registers in the same way that `RET` `POPs` a saved return address into RIP ans resume execution wherever it was.

![Pasted image 20260114063514](../../Files/Attachments/Pasted%20image%2020260114063514.png)
## note
hardware generated interrupts are made by for example the keyboard, network card etc

## Software interrupts in detail
A **Software Interrupt** (often called a **Trap** or **Exception**) is how a program running in user space (like your terminal or browser) gets the attention of the operating system kernel (the core of Ubuntu) to do something privileged.

#### 1. When do they occur?
Unlike hardware interrupts (which come from a mouse click or network card), software interrupts occur synchronously—they happen at a specific point in your code instructions. They generally happen in two scenarios:

- **Intentional Requests (System Calls):** When your program needs to access hardware or system resources.
    - _Example:_ You save a file in `vim`. Your software cannot write directly to the hard drive. It triggers a software interrupt to say, "Hey Kernel, please write this data to the disk."

- **Unintentional Errors (Exceptions/Faults):** When your program does something the CPU cannot handle or considers illegal.
    - _Example:_ Dividing by zero or trying to access RAM that doesn't belong to the program (Segmentation Fault). The CPU triggers an interrupt to tell the OS, "This program is misbehaving."
#### 2. Where do they come from?
They come directly from the **CPU Instruction Set**.

Just as there are instructions to add numbers (`ADD`) or move data (`MOV`), there are specific instructions designed solely to trigger these interrupts.

- **Legacy x86:** The famous `INT 0x80` instruction (often used in older Linux systems).
- **Modern x64 (Your Ubuntu):** The `SYSCALL` instruction (optimized for faster transitions).
#### 3. The Mechanism (The "Shift")
You previously mentioned wanting to remember **"how the shift occurs."** This is that moment. This is the transition from **User Mode** (Ring 3) to **Kernel Mode** (Ring 0).

Here is the step-by-step lifecycle of a software interrupt (e.g., a `read()` system call):

1. **The Trigger:** The user program loads the necessary arguments into CPU registers (e.g., "I want to read file X") and executes the `SYSCALL` or `INT` instruction.
2. **The Suspension:** The CPU immediately pauses the current program. With `INT` it saves the **Context** (the Instruction Pointer and current flags) onto the Kernel Stack. With `SYSCALL` it saves them in `RCX` and `R11` instead. This marks the "bookmark" so it can return later.
3. **The Mode Switch:** The CPU switches hardware privilege levels from **User Mode** (restricted) to **Kernel Mode** (unrestricted).
4. **The Lookup:** With `INT` the CPU looks at a special table called the **IDT (Interrupt Descriptor Table)**. `SYSCALL` skips the IDT and takes the address from the `IA32_LSTAR` MSR. It uses the interrupt number to find the memory address of the handler code.
    - _Analogy:_ It looks up "System Call" in the index to find the page number where the instructions are written.

5. **The Execution (ISR):** The CPU jumps to that address and runs the **Interrupt Service Routine (ISR)** inside the Linux Kernel. The kernel performs the file read operation.
6. **The Return:** Once finished, the kernel executes a return instruction (`IRET` or `SYSRET`).
7. **The Restore:** The CPU restores the saved context, switches back to **User Mode**, and the user program resumes exactly where it left off, but now with the result of the operation.
#### 4. What does it do? (The Purpose)
Why go through all this trouble instead of just letting the program write to the disk directly?

- **Protection:** It prevents a buggy or malicious program from crashing the whole system. If your browser crashes in Ubuntu, the Kernel survives because the browser was isolated in User Mode.
- **Abstraction:** The programmer doesn't need to know how to talk to a specific hard drive or WiFi card. They just issue a software interrupt, and the Kernel handles the specific hardware drivers.


video : https://www.youtube.com/watch?v=eRuvs5_Tx3Q

## Interrupt instructions

- INT n : invokes interrupt n , in the IDT interrupt descriptor table some interrupts expect some error code. INT does not push any error code and therefore a handler may not behave correctly
- IRET (interrupt return): returns from an interrupt popping all saved state back into the correct registers
- INT3 : with a special one byte `0xCC` opcode form that can be used to invoke interrupt 3 for software debug breakpoint
- INT1 : special one byte `0xF1` opcode form that can be used to invoke interrupt 1 to fake a hardware debug breakpoint
- INTO : invoke overflow interrupt if the overflow flag OF in RFLAGS is set to 1 (like conditional INT 4)
- UD2 : invoke invalid opcode interrupt (same as int 6)

interrupts are another way ([Call gates](Call%20gates.md)) to do privilege level escalation, for example a code is running CPL = 3 then an interrupt occurs and that is gonna make it break into the kernel and executes at CPL = 0 (common way)

when an interrupt occur where does the information get pushed onto the stack, [Task State Segment (TSS)](Task%20State%20Segment%20%28TSS%29.md) is important

## Segfault

segmentation fault have nothing to do with segmentation, the reality is that for most segmentation errors they will generate a general protection fault, segmentation is not used to protect memory its actually paging so if you access invalid memory you are getting a page fault

segfault is a Unix signal SIGSEGV signal segment violation, but signals are an OS level abstraction and this fault inst a x86 fault
