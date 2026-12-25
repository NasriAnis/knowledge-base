![](../../Files/Attachments/Pasted%20image%2020260307074218.png)

## Memory layout

- **Stack** - region of memory is added or removed using "last-in-first-out" (LIFO) procedure [ref 2](https://en.wikipedia.org/wiki/Stack_\(abstract_data_type\))
- **Heap** - region for dynamic memory allocation [ref 3](https://en.wikipedia.org/wiki/Heap_\(data_structure\))
- **Program Image** - The PE executable code placed into memory
- **DLLs** - Loaded DLL images that are referenced by the PE
- **TEB** - Thread Environment Block stores information about the current running thread(s) [ref 4](https://en.wikipedia.org/wiki/Win32_Thread_Information_Block)
- **PEB** - Process Environment Block stores information about loaded modules and processes. [ref 5](https://en.wikipedia.org/wiki/Process_Environment_Block)

![](../../Files/Attachments/Pasted%20image%2020260307074053.png)

## PE header

The PE header provides information to operating system on how to map the file into memory. The executable code has designated regions that require a different memory protection (RWX)

- Read
- Write
- Execute

![](../../Files/Attachments/Pasted%20image%2020260307074200.png)
