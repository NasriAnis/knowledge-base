| **Feature**       | **Port I/O (PIO)**                     | **Memory-Mapped I/O (MMIO)**               |
| ----------------- | -------------------------------------- | ------------------------------------------ |
| **Instruction**   | Specialized (`IN`, `OUT` in x86).      | Standard (`MOV`, `LDR`).                   |
| **Address Space** | Separate 64KB "I/O space."             | Part of the standard RAM address space.    |
| **Complexity**    | Simple but requires special CPU logic. | Uses the existing memory controller logic. |
| **Performance**   | Generally slower (legacy).             | High speed (usually mapped uncacheable).      |

- **In MMIO:** The CPU treats the hardware register exactly like a memory address. The redirection happens after address translation, in the memory controller / system agent. If the address falls within a range reserved for the GPU, the Northbridge/PCIe controller intercepts the request before it hits the actual RAM sticks.

- **In PIO:** There is a specific pin on older CPUs (or a specific signal in the bus protocol) that toggles to say, "I am not looking for RAM right now; I am looking for an I/O Port."

## How the hardware tells them apart

Saw in arch 2001 [Port IO](../OS%20internals/Port%20IO.md), interest us because we can see BIOSes using port IO to access PCIe configuration space as well as other peripherals during boot time.

The port IO address space is completely separate from the address space, not like MMIO use a mov to access something we have to use dedicated IN and OUT assembly instructions.

![](../../Files/Attachments/Pasted%20image%2020260207060805.png)

we can combine ports. Each port is mapped to a peripheral device.
#### How is PIO and MMIO distinguished by the hardware ?

![](../../Files/Attachments/Pasted%20image%2020260207061019.png)

in the late Intel 8088 there was an IO pin that allows the processor know if a particular access is destined for memory or port IO.
### Note

**There aren't separate physical pins for PIO vs MMIO**

Instead, the CPU uses **control signals** on the system bus to indicate what type of access is happening:

**Key Control Signals:**

1. **M/IO# (Memory/IO) pin** (on x86 processors)
    - When HIGH: Memory access (MMIO or regular RAM)
    - When LOW: I/O port access (PIO)
    - The `#` means active-low
2. **Other signals that work together:**
    - Address lines (tell which port/address)
    - Data lines (carry the actual data)
    - Read/Write control signals

**How the CPU "Knows":**

The CPU doesn't automatically know - **the instruction itself determines it**:

- **PIO instructions**: `IN`, `OUT`, `INS`, `OUTS`
    - CPU sets M/IO# pin LOW
    - Puts port address on address bus (only lower 16 bits used)
- **Memory instructions**: `MOV`, `LOAD`, `STORE`, etc.
    - CPU sets M/IO# pin HIGH
    - Puts memory address on address bus (full address width)

**On the Device Side:**

Devices watch the M/IO# line:

- If LOW and the address matches their port range → device responds (PIO)
- If HIGH and the address matches their memory-mapped range → device responds (MMIO)

**Example:**
```assembly
IN  AL, 0x60    ; CPU sets M/IO# = LOW, address = 0x60 (keyboard port)
MOV AL, [0x60]  ; CPU sets M/IO# = HIGH, address = 0x60 (memory location)
```

Same address (0x60), but completely different devices respond based on the M/IO# signal!
