used to read and write to EFLAGS.

# PUSHFQ
used to push the 64bits value of RFLAGS on the stack so it can be edited. then pop it back to the register.
# POPFQ
used to pop from stack to the RFLAG, there are some flags which will not be transferred from the stack to RFLAGS unless in ring 0 kernel mode.

![Pasted image 20260107154707](../../Files/Attachments/Pasted%20image%2020260107154707.png)
![Pasted image 20260107154727](../../Files/Attachments/Pasted%20image%2020260107154727.png)
