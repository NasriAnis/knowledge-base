a stack is a last in first out data structure where data is pushed on to the top of the stack and popped off the top.

the stack grows to lower memory addresses. contrary to the heap.

sp points to the top of the stack thus the lower address.

on the stack we find local variables, return addresses, save space for registers so functions can share registers without smashing the value for each other, dynamically allocated stack memory via `alloca()` (note: `malloc()` allocates on the **heap**, not the stack), stack cookies or canary, arguments passed on the stack, save space for spilled registers when the compiler juggle too many in a function. 

## Structs

the struct is stored as it is on the stack, no modification on the storage order.

when using struct and storing a small variable to the stack an initialization is made with the short variable like the following :

![Pasted image 20251210053704](../../Files/Attachments/Pasted%20image%2020251210053704.png)

so the `__attribute__((packed))` is used to squish everything
