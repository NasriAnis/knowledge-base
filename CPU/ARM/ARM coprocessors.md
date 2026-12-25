ARM offers the concept of co-processors, a co-processor an auxiliary processing unit that works alongside the main ARM CPU core to handle specialized tasks more efficiently than the main core could on its own. They extend the ARM instruction set, allowing for dedicated hardware to process tasks like floating-point arithmetic, system configuration, or cryptography, which improves overall system performance and power efficiency.

If the system supports a memory management unit MMU then its settings must be exposed to boot or kernel code. On x86 these settings are stored in `CR0` and `CR4`, in ARM they are stored in co-processor 15.

Co-processors in ARM are identified from `CP0` to `CP15` (when used with code they are referred to as `P0`...).

The first 13 are either optional or reserved by ARM, the optional ones can be used by the manufacturers to implement manufacturer-specific instructions or features.

Each co-processor contains additional opcodes and registers that can be controlled through special ARM instructions.

`CP10` : usually used for floating point supports
`CP11` : NEON support
`CP14` and `CP15` : debug and system settings
`CP15` : usually known as the system control co-processor and stores most of system settings (caching, paging, exceptions...)

![](../../Files/Attachments/20260406210629.png)

Each coprocessor has 16 registers and eight corresponding opcodes. The semantic of these registers and opcodes is specific to the coprocessor. Accessing coprocessors can only be done through the `MRC` (read) and `MCR` (write) instructions.

Syntax:
- MCR p, o, Rd, CRn, CRm, q (Move ARM register to coprocessor)
- MRC p, o, Rd, CRn, CRm, q (Move coprocessor register to ARM register)

Arguments:
- p: Coprocessor number (e.g., p15 for system control).
- o: Coprocessor opcode (Opcode1).
- Rd: ARM source/destination register (R0-R14).
- CRn: Coprocessor register (c0-c15).
- CRm: Second coprocessor register.
- q: Additional opcode (Opcode2).

Because there are so many registers and opcodes within each coprocessor, you must read the documentation to determine the precise meaning of each.

Attempts to read certain registers without sufficient privilege will result in an exception. In practice, you will infrequently see these instructions in user-mode code; they are commonly found in very low-level code such as ROM, boot loaders, firmware, or kernel-mode code.
