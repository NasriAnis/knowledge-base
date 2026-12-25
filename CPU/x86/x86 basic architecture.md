The basic architecture is made up of a CPU, memory and I/O devices which are input/output devices which are all connected by a system bus as detailed below.

![](https://0xinfection.xyz/reversing/imgs/1520249055678.jpg)

#### The CPU consists of 4 parts which are:

1)Control Unit - Fetches instructions from memory, decodes them and directs the other units.
2)Execution Unit - Executes the decoded instructions (ALU operations, memory accesses).
3)Registers - Internal CPU memory locations used a temporary data storage.
4)Flags - Indicate events when execution occurs.

![](https://0xinfection.xyz/reversing/imgs/1520178351635.jpg)

the CPU fetches the bytes of the next instruction from the address in EIP (x86 instructions are variable length, 1 to 15 bytes) and loads them into the CPU. At this point the CPU looks at the binary pattern of bits within the double word and begins executing the procedure that the fetched machine instruction directs it to do.

Upon completion of executing an instruction, the CPU goes to memory and fetches the next machine instruction in sequence. The CPU has a register, which we will discuss registers in a future tutorial, called the EIP or instruction pointer that contains the address of the next instruction to be fetched from memory and then executed.
