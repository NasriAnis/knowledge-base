## ISA

An ISA (Instruction Set Architecture) is the interface between a computer's hardware and its software specifically, the set of instructions a processor can execute, along with the rules for how those instructions work.

in short it defines what the hardware can execute aka what the hardware understands.

this is a layer of abstraction for the compiler writer and the processor designer.

Concretely, an ISA defines:

- **Instructions** — the operations the CPU supports (add, load, store, branch, etc.) and their encoding (opcodes, formats)
- **Registers** — how many there are, their sizes, and their purposes
- **Memory model** — how memory is addressed, byte ordering (endianness), addressing modes
- **Data types** — what sizes of integers/floats the hardware natively handles
- **Calling conventions and privilege levels** (often, though sometimes considered part of the ABI instead) [ISA vs ABI](ISA%20vs%20ABI.md)

Some known ISA:
- x86-64
- ARM
- RISC-V
- Xtensa

## ABI

An ABI (Application Binary Interface) is one level up from the ISA, its the contract that let the compiled binaries work together, like calling a library, loading n executable, or linking two object files.

in short it defines the conventions software must follow on top of the hardware aka how compiled code is expected to use the instructions/registers/memory the [ISA](ISA%20vs%20ABI.md) give.

- [x86 calling conventions](x86/x86%20calling%20conventions.md) — which registers hold arguments, which hold the return value, which registers a callee must preserve vs. is free to clobber, how the stack is laid out for a function call
- **Data type sizes and alignment** — how big an `int`, `long`, pointer, etc. are, and their required alignment in memory
- **Struct/data layout** — how fields are padded and ordered in memory
- **Name mangling** (for C++) — how function/symbol names get encoded so linkers can match them
- **System call interface** — how a program asks the OS kernel to do something (e.g., which register holds the syscall number)
- **Executable/object file format** — ELF on Linux, Mach-O on macOS, PE on Windows

---

Note: 
Each operating system has his own ABI for example x86-64 Linux (System V AMD64) and x86-64 Windows use _different_ calling conventions — Windows x64 passes the first four args in RCX/RDX/R8/R9, System V uses RDI/RSI/RDX/RCX/R8/R9, and shadow space vs. red zone stack conventions differ too. Same processor, incompatible ABIs.
