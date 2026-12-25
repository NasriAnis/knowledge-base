The ARM architecture defines sixteen 32 bit general purpose registers numbered from `R0 to R15`. While all of them are available to the app programmer (in practice the first 13 registers, R0 to R12, are for general use) and the last three have special meaning in the architecture.

- `R13` denoted as the stack pointer (SP)

- `R14` denoted as the link register (LR), holds the return address during a function call. Some instructions implicitly use this register such as `BL` that stores the return address in LR before branching. In code that does not use LR it can be used as a GPR.

- `R15` denoted as the program counter (PC), When executing in ARM state PC is the address of the current instruction + 8 (two ARM instructions ahead). In thumb state it is + 4 (two 16 bit thumb instructions ahead). Writing an address to PC will cause execution to start at that address.

## Note :
When directly reading PC it follows the definition but when debugging (using gdb) PC points to the instruction that is to be executed.

The reason for this is due to legacy pipelining from older ARM processors which always fetched two instructions ahead of the current execution instruction, it doesnt really matter nowadays and this ensure with earlier processors.

## Execution state flags
ARM stores information about the current execution state in the current program status registers `CPSR` (similar to the `RFLAG` and `EFLAGS` registers in x86). There are many flags in the `CPSR` the application program status register `APSR` is one of its aliases.

`CPSR` Flags :
![](../../Files/Attachments/20260404201803.png)

- E (Endianness bit) : ARM can operate in either big or little endian mode (0 -> little, 1 -> big), Most of the time little is used.

- T (Thumb bit) : This is set if it is in Thumb state.

- M (Mode bits) : These bits specify the current privilege mode (USR, SVC, etc)
