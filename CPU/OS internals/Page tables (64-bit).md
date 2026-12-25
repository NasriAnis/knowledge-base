## 4-level paging

![](../../Files/Attachments/Pasted%20image%2020260122063451.png)

![](../../Files/Attachments/Pasted%20image%2020260122063533.png)
the 40 bits you see is the result of the `MAXPHYADDR`, in 64 bits each entry is 8B values

![](../../Files/Attachments/Pasted%20image%2020260122064058.png)

![](../../Files/Attachments/Pasted%20image%2020260122064156.png)

## 5-level paging

This section is optional, since many desktop systems do not support 57-bit linear addresses / 5-level paging. OSes like Windows and Linux support it, but you’re very unlikely to be running a system which has hardware which supports it.

![](../../Files/Attachments/Pasted%20image%2020260122064354.png)

### LA57
- if `CPUID.(EAX=07H,ECX=0):ECX.LA57[bit 16]` = 1, the processor supports 57 bit linear addresses
- This then also supports 5 level paging, which behaves just like 4 level / 48 bit linear address paging

![](../../Files/Attachments/Pasted%20image%2020260122064639.png)

4KB, 2MB and 1GB pages all work as in 4-level paging

![](../../Files/Attachments/Pasted%20image%2020260122065017.png)

![](../../Files/Attachments/Pasted%20image%2020260122065041.png)
