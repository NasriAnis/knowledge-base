## Basics

1. In ARM instruction length has fixed width (16 bits or 32 bits, depending on the state)
2. ARM instruction set is very small compared to x86, but it offers more general-purpose registers.
3. ARM uses a load- store model for memory access. To compute on a value in memory you must first load it into a register (`ldr`), compute (addition, subtraction etc), then store it back (`str`), unlike x86.

## Data types

The supported data types in ARM are :
- 8 bits (byte)
- 16 bit (half-word)
- 32 bit (word)
- 64 bit (double-word)

## Privilege levels

ARM (ARMv7-A, 32-bit) offers eight processor modes (x86 has 4 privilege rings, 0 to 3) :
■ User (USR)
■ Fast interrupt request (FIQ)
■ Interrupt request (IRQ)
■ Supervisor (SVC)
■ Monitor (MON)
■ Abort (ABT)
■ Undefined (UND)
■ System (SYS)

Code running in a given mode has access to certain privileges and registers that others may not; for example, code running in USR mode is not allowed to modify system registers (which are typically modified only in SVC mode).

USR is the least privileged mode. While there are many technical differences, for the sake of simplicity you can make the analogy that USR is like ring 3 and SVC is like ring 0. Most operating systems implement kernel mode in SVC and user mode in USR. Both Windows and Linux do this.

## ARM and Thumb state

ARM processors can operate in two state ARM (always 32 bit instructions) and thumb (either 16 or 32 bits instructions), these two only determine the instruction set not the privilege level.

Which state the processor executes in depends on two conditions:

  ■ When branching with the BX and BLX instruction, if the destination register’s least significant bit is 1, then it will switch to Thumb state. (Although instructions are either 2- or 4-byte aligned, the processor will ignore the least significant bit so there won’t be alignment issues.)

  ■ If the T bit in the current program status register (CPSR) is set, then it is in Thumb mode. The semantic of CPSR is explained in the following section, but for now you can think of it as an extended EFLAGS register in x86.

While most Thumb and ARM instructions have the same mnemonic, 32-bit Thumb instructions have a .W suffix.

## Boot

When an ARM core boots up, most of the time it enters ARM state and remains that way until there is an explicit or implicit change to Thumb. In practice, many recent operating system code mainly uses Thumb code because higher code density is wanted (a mixture of 16/32-bit wide instructions may be smaller in size than all 32-bit ones); applications can operate in whatever mode they want.

## Extensions

Additional extensions can be added to the processor licensed from ARM (like Apple, Nvidia etc...). The base instruction set is always implemented and defined by the ARM manual and additional extensions can be added to the processor.

examples :
- Jazelle : natively execute java bytecode.
- Thumb : add extension that adds instructions that can be 16 or 32 bits in width.
- Debug

Each extension is represented by a letter (J, T, D, etc...), this is only used for ARM version smaller then v7.

ARMv7, which instead uses three profiles (Application, Real-time, and Microcontroller) and model name (Cortex) with different features.

For example, ARMv7 Cortex-A series are processors with the application profile; and Cortex-M are meant for microcontrollers and only support Thumb mode execution.
