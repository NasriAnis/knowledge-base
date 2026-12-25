- there is a specific register which points at the base 0th entry of the IDT, IDTR

when an interrupt/exception occurs the hardware auto 
- consult the IDTR
- finds the appropriate offset in he IDT
- pushes the saved state onto the stack (location determined by the TSS) 
- changes CS:RIP (as the new executable state) to the address of the interrupt handler, as read from the IDT entry (interrupt descriptor)
## IDTR
looks exactly as the GDTR
![Pasted image 20260115201219](../../Files/Attachments/Pasted%20image%2020260115201219.png)
the Upper 64 bits of the register specify the linear address where the IDT is stored, the lower 16bits specify the size of the table in bytes.

instructions
- LIDT load 10 bytes from memory into IDTR (kernel space only)
- SIDT store 10 bytes of IDTR to memory

windbg uses IDTL that hold only the bottom 16bit

![Pasted image 20260115205214](../../Files/Attachments/Pasted%20image%2020260115205214.png)

## IDT
- an array f <= 256 16 byte descriptor entries
- 0 through 31 are reserved for architectural specific exceptions and interrupts 
- 32 - 255 are user defined
- while it interacts with segments, you can think of it as being an array of function far pointers and when interrupt n is invoked by software or hardware execution transfers to the address pointed to by he nth descriptor in the table

![Pasted image 20260115205808](../../Files/Attachments/Pasted%20image%2020260115205808.png)
video : https://www.youtube.com/watch?v=1mHMEo6LM_s

![Pasted image 20260115210026](../../Files/Attachments/Pasted%20image%2020260115210026.png)
![Pasted image 20260115210142](../../Files/Attachments/Pasted%20image%2020260115210142.png)

## Interrupt descriptors

inside the IDT here is Descriptors and they describe one of two gate types
- interrupt gate
- trap gate

the only difference between them is how the processor handles the IF flag in the EFLAGS register

format of the interrupt gate descriptor:
![Pasted image 20260116190713](../../Files/Attachments/Pasted%20image%2020260116190713.png)
similar to other descriptor and call gates, this looks like a far pointer
### type
the type is binary 1110 for interrupt gate and 1111 for trap gate.

![Pasted image 20260116191006](../../Files/Attachments/Pasted%20image%2020260116191006.png)
### p
present bit should be set to 1 to indicate this is a valid / filled in entry, and 0 otherwise
### dpl
descriptor privilege level, and only checked when a software interrupt is occurring and not hardware interrupt

only allowed if CPL <= DPL
### ist
interrupt stack table and as we have seen in the TSS hat it would be seven possible values that can be specified for that interrupt i want the RSP to be from that table.

if IST is non zero:
![Pasted image 20260116191700](../../Files/Attachments/Pasted%20image%2020260116191700.png)

if it is zero use the DPL:
![Pasted image 20260116191710](../../Files/Attachments/Pasted%20image%2020260116191710.png)

## How the CPU finds the handler

To understand how the **IDTR** works, it helps to think of it as the "Master Map" for the CPU's emergency response system. When an event occurs—like a program crashing or a keyboard being pressed—the CPU needs to stop what it is doing and find the right code to handle the situation.

Here is the step-by-step logic of why and how the CPU "searches" through these structures.

---

### 1. What is the IDTR and Why is it used?

The **IDTR (Interrupt Descriptor Table Register)** is a small register inside the CPU that acts as a pointer.

- **The Problem:** The Interrupt Descriptor Table (IDT) is very large (4KB), so it stays in RAM. The CPU doesn't automatically know where in RAM the OS has hidden this table.
    
- **The Solution:** The OS "tells" the CPU where the table is by loading its address into the **IDTR**. Without this register, the CPU would be "blind" and wouldn't know how to react to any interrupt.
    

### 2. When is it used?

It is used every time there is a "context switch" caused by an interrupt or exception:

- **Exceptions:** Your code does something illegal (like dividing by zero or a page fault).
    
- **Hardware Interrupts:** A mouse moves, a key is pressed, or a timer goes off.
    
- **Software Interrupts:** A program makes a "System Call" (like `INT 3` for a breakpoint) to talk to the Kernel.
    

---

### 3. The Search Sequence: How the "Chain" works

When an interrupt (let's say Interrupt 3) happens, the CPU follows this exact sequence to find the handler and the stack:

#### Step A: Find the Table (**IDTR**)

The CPU looks at the **IDTR** to find the Base Address of the table in memory.

> _In your case, this was `0xfffffe0000000000`._

#### Step B: Find the "Gate" (**IDT**)

The CPU jumps to that address, skips to the correct entry (Vector 3), and reads the 16-byte **Descriptor**. This descriptor tells the CPU:

1. Which code segment to use (The Segment Selector).
    
2. The address of the handler function (The Offset).
    
3. The privilege level needed (DPL).
    
4. If a special stack is required (IST).
    

#### Step C: Verify the Permissions (**GDT**)

The "Segment Selector" inside that IDT entry is actually an index for the **GDT (Global Descriptor Table)**. The CPU checks the GDT to ensure the code segment is valid and that the CPU has permission to "shift" into that segment.

#### Step D: Setup the Stack (**TSS**)

Finally, the CPU needs a place to save the registers so it can go back to your program later.

- If the IDT entry has a **non-zero IST index** (like your Row 1 and 2), the CPU looks at the **TSS (Task State Segment)**.
    
- It finds the **TR (Task Register)** to locate the TSS in memory.
    
- It pulls the new `RSP` address from the TSS and "shifts" the stack pointer there.
    

---

### Summary of the "Shift"

The IDTR is the starting point. It allows the CPU to bridge the gap between **Hardware** (the CPU register) and **Software** (the tables the OS built in RAM).

1. **IDTR** $\rightarrow$ Points to the **IDT**.
    
2. **IDT Entry** $\rightarrow$ Points to the **Handler Code** and the **IST index**.
    
3. **GDT** $\rightarrow$ Validates the **Code Segment**.
    
4. **TSS** $\rightarrow$ Provides the **Stack (RSP)** for the handler to work on.
    

This entire chain happens in a fraction of a microsecond every time you move your mouse or a program crashes.

---
---
In the world of x86 architecture, the **GDT** and **LDT** are part of the memory management and protection system. While the **IDT** tells the CPU how to handle _events_, the **GDT** and **LDT** tell the CPU what parts of memory it is allowed to _access_.

---

### 1. The GDT (Global Descriptor Table)

The **GDT** is the "master registry" of memory segments for the entire system.

- **Role**: It defines the characteristics of various memory segments, such as their base address, size (limit), and access privileges (Ring 0 vs. Ring 3).
    
- **Mandatory**: Every 64-bit system (like your current QEMU setup) **must** have a GDT to define at least one Code Segment and one Data Segment.
    
- **System Links**: The GDT also holds "System Descriptors," which are pointers to other important structures like your **TSS** (Task State Segment).
    
- **The GDTR**: Just like the IDTR points to the IDT, the **GDTR** register points to the GDT.
    

---

### 2. The LDT (Local Descriptor Table)

The **LDT** was designed to be a "mini-GDT" specific to a single program or task.

- **Role**: While the GDT is system-wide, the LDT can be different for every process, allowing each program to have its own private memory segments.
    
- **Modern Status**: Most modern 64-bit Operating Systems (like the Debian kernel you are running) **do not use the LDT**.
    
- **Paging**: Instead of using LDTs for isolation, modern systems use **Paging**, which is a more flexible way to manage memory. In your `info registers` output, the `LDT=0000` entry usually confirms it is unused.
    

---

### 3. How the "Chain" Connects (GDT $\rightarrow$ IDT $\rightarrow$ TSS)

To understand the "shift" you’re interested in, you have to see how these tables work together during an interrupt:

1. **Interrupt Occurs**: The CPU looks at the **IDTR** to find the **IDT**.
    
2. **Find the Selector**: The IDT entry contains a **Segment Selector**.
    
3. **Check the GDT**: The CPU uses that Selector as an index to search the **GDT**.
    
    - _Example_: If the Selector is `0x10`, the CPU looks at entry 2 of the GDT (counting from 0).
        
4. **Validate Permissions**: The GDT entry tells the CPU if the segment is a "Kernel Code Segment" (Ring 0).
    
5. **Final Shift**: If the permissions are correct, the CPU "shifts" its privilege level and jumps to the handler address found in the IDT.
    

---

### 4. Summary Table

| **Feature**          | **GDT (Global)**                           | **LDT (Local)**                 |
| -------------------- | ------------------------------------------ | ------------------------------- |
| **Scope**            | System-wide (All processes)                | Per-process (Private to a task) |
| **Requirement**      | Mandatory for x86-64                       | Optional (Rarely used today)    |
| **Pointer Register** | **GDTR**                                   | **LDTR**                        |
| **Key Content**      | Code/Data Segments and the **TSS pointer** | Task-specific segments          |
