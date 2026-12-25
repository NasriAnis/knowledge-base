## Lab Instructions

1. Run `!idt 0n14` to print out the Interrupt 14 (Page Fault) handler address.
2. Set a **hardware** breakpoint on that address.
3. Continue execution, and wait for the breakpoint to fire.
4. Once it fires, examine the top of the stack, and compare it to the error code definition and stack contents definition from the slides.

https://youtu.be/A1zmAa8IkKk
---
we first print the value of the interrupt 14 that is the page fault handler.
![](../../Files/Attachments/Pasted%20image%2020260129081016.png)

we make then a hardware breakpoint at that address and continue execution at one time something will occur in the system :
![](../../Files/Attachments/Pasted%20image%2020260129081455.png)

now we have to see memory and CR2:
![](../../Files/Attachments/Pasted%20image%2020260129081718.png)
CR2 holds the linear address that a program tried to access when the page fault occur d.

![](../../Files/Attachments/Pasted%20image%2020260129081802.png)
by this command we can see what it things about the address.

by looking at where RSP point we can understand whats happening by comparing with the page fault error code we saw previously [Page faults](Page%20faults.md)

![](../../Files/Attachments/Pasted%20image%2020260129082052.png)

here it is. this fault was caused by a page level protection violation and a write fault.

we are also expected to see al of RIP CS RFLAGS RSP SS in the stack RSP +8 / +16 etc

by using the value of RIP we can now where the execution was when a fault caused :
![](../../Files/Attachments/Pasted%20image%2020260129082452.png)

e can see that the r14 + 8 address calculation was wrong, the address it tried to access ca be seen in CR2

![](../../Files/Attachments/Pasted%20image%2020260129082744.png)
we can see that it is a read only space.

#lab
