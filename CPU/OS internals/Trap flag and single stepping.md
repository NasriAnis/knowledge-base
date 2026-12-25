conclusion : https://www.youtube.com/watch?v=yK3Ezxhjerw
# Single step
there they use the trap flag:
![](../../Files/Attachments/Pasted%20image%2020260131064814.png)

when TF is 1, it causes a debug exception after every instruction. this is called "single step" mode, useful for capabilities such as step into, but also step out which just single steps until it steps through a RET.

Remember that if the debug exception is in response to single stepping it sets the DR6.BS flag, the processor clears the TF flag before calling the exception handler, so if the debugger wants to keep single stepping it needs to set it again before returning.
