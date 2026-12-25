it is sometimes useful to disable some interrupts, like to stop an interrupt from occurring in the middle of handling another interrupt.

this is called masking.

the interrupt flag IF in the RFLAGS register is cleared automatically whenever an interrupt occurs through an Interrupt gate, but if it goes through a trap gate it is not cleared and this is the only difference between trap and interrupt gate.

Maskable interrupt can be manually masked by clearing the IF
- CLI clear IF
- STI set IF (both requires ring 0)

![Pasted image 20260117173843](../../Files/Attachments/Pasted%20image%2020260117173843.png)

# exceptions
even if the IF flag is masked it does not stop the previously software interrupts like INT N/ INT1/INT3/INTO/UD2 

the IF also does not mask a non maskable interrupt `IDT[2]`
