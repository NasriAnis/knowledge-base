This is a way to transition between rings, a way to transfer control from one segment to another segment at a different privilege level.
# The old way
### we have call gate descriptor
![Pasted image 20260111142928](../../Files/Attachments/Pasted%20image%2020260111142928.png)
this is one the 16 byte system segment descriptor types of things that fits into the GDT or LDT tables, whats interesting is that it has a segment selector and a segment offset that allows for a 64 bit value 

unlike the segment descriptors that we have seen that has some sort of segment base and segment limit this have a thing to a far pointer (segment selector + offset)

![Pasted image 20260111143500](../../Files/Attachments/Pasted%20image%2020260111143500.png)
## how to call a call gate
To transition from CPL 3 to CPL 0 you would issue a CALL instruction with a far pointer that had a segment selector that pointed at a call gate segment descriptor 

the call gate is a segment descriptor but is also a far pointer:
![Pasted image 20260111143917](../../Files/Attachments/Pasted%20image%2020260111143917.png)
 the offset in the far pointer to call gate is not used at all. the offset is taken from the call gate and the base from the code segment and then point the actual address where the code to run is found.

for a better understanding:
![2026-01-11 14-51-46](../../Files/Attachments/2026-01-11%2014-51-46.mkv)
this way by calling a call gate up to some code running in kernel space at some address that the kernel has set up by filling the call gate into the GDT or LDT
## How to get back
to return from a call throught a call gate:
- a normal call pushes RIP
- a inter privilege far call through a call gate pushes SS:RSP and CS:RIP 
- ret can pop those back off the stack to return from an inter privileged far call
# Note
no one uses this method anymore.
# blog
Blog post where Alex Ionescu mentioned how call gates could have been abused in the past on Windows to manipulate the LDT in order to insert a call gate which could lead to an arbitrary kernel memory write: [https://www.alex-ionescu.com/?p=340](https://www.alex-ionescu.com/?p=340)
