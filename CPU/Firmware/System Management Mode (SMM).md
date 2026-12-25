In the beginning of this class we talked about real mode and the reset vector, know is about the system management mode which is set up by the firmware.

![](../../Files/Attachments/Pasted%20image%2020260221055727.png)
## Whats an SMM

this is the most privileged x86 processor operating mode (although Intel is adding hardware mechanism to make it less privileged), the SMM is able to read and write from any ones RAM but not the opposite.

The SMM is dealing with rewriting the BIOS write enable to 0 if some one sets it and the OS doesn't want you to write to the flash.

SMM executes in the background without the need of the OS to get involved, a SMI (System management interrupt) happens, the CPU's transition to this mode, execute some code and then gets back to the OS where they let off. [Interrupts and exceptions](../OS%20internals/Interrupts%20and%20exceptions.md)

When entering SMM all processor have to make the transition to SMM basically everything on the system stops runs the code and then get back.

When entering SMM the code starts out with paging disabled with 16 bit code and segment typically the code immediately sets up 32 bit or 64 bit paging within SMM making it much more as protected mode than real mode.

SMM is only entered through system management interrupts and exited through a special instruction the RSM (resume). 

that instruction may only be executes through a processor that is in SMM in other places it causes a fault.

![](../../Files/Attachments/Pasted%20image%2020260221061442.png)

we can see SMI and RSM.

![](../../Files/Attachments/Pasted%20image%2020260221061602.png)

The main point of SMM is as the name says Manage the system, management of power, security but it is just for any code that the OEM wants to run in a isolated environment that can be independent of the OS.

We cant directly inspect SMM from an OS, the SMM code is set up by the BIOS (write code to memory regions and lock it down and the code is available for SMI).

This SMI handler code can be found by digging inside the BIOS SPI flash image.

That also means protecting SMM is a matter of protecting the SMRAM code (SMM code at runtime) and also protecting the SPI flash.

SMM is entered via the SMI pin on the processor or through the Advanced Programmable Interrupt Controller (APIC).

In reality this days there is no SMI wire, intel reduced the amount of PINS and have the notion of virtual legacy wires which are messages communicated between the PCH and CPU over the DMI interface.

![](../../Files/Attachments/Pasted%20image%2020260221063347.png)

SMI have to be considered a completely different type of interrupts, they cant be masked by the interrupt flag or the clear interrupt flag ASM instruction, or anything with he interrupt descriptor table. things like NMI non maskable interrupts loses the race if the SMI and non maskable interrupt occurs at the same time (the SMI is the first and most powerful interrupt)

## Entry and exit

- When receiving an SMI, the processor waits for all instructions to complete and stores to complete
- SMI interrupts are handled on an architecturally defined "interruptible" point in program execution
  - Like an instruction boundary:

```asm
XOR EAX, EAX   ; <-- Architecturally "interruptible" point
ADD EAX, 1
```

- Processor saves the context in SMRAM and begins executing the SMI handler
- In a multi-core processor, no SMI handler code is executed until all cores have performed the above and entered SMM

### Exiting SMM : RSM

**RSM — Resume from System Management Mode**
![](../../Files/Attachments/Pasted%20image%2020260222065630.png)

- The only way to exit SMM is through the RSM instruction - Or system reset/shut down - Returns control to the environment that was interrupted by the SMI - The processor's operating mode (e.g. long mode) and state is restored from the save state area within SMRAM - If the processor detects invalid state information during state restoration, it enters the shutdown state - RSM can only be executed from within SMM - So if you see this, you are looking at SMM code

https://www.youtube.com/watch?v=24stzwojh2k
