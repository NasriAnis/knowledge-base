from the manual :

"In addition to transferring data to and from external memory, IA-32 processors can also transfer data from input / output ports (I/O ports)"

"I/O ports are created in system hardware by circuits that decodes the control, data and address pins on the processors. these I/O ports are then configured to communicate with peripheral devices."

"An I/O can be any input port, and output port or bidirectional port."
### Ports
there are `2^16` 8 bit IO ports, numbered from 0 to 0xFFFF. and if you want to access sizes larger than 8 bit at a time the hardware needs to support accessing at 2 or 4 byte granularity via a port that takes consecutive ports. for example if port 0 had 4 byte access capability it would be 0, 1, 2, 3 access at the same time.

when the hardware access large 32 bit ports they should be aligned to addresses that are multiples of four (0, 4, 8...)
### Accessing ports
you cannot use the IN /OUT instructions to access the ports unless you have sufficient privileges. There is a 2 bit IOPL (IO privilege level) field in the RFLAGS, you can only perform IO if CPL <= IOPL

![](../../Files/Attachments/Pasted%20image%2020260201073713.png)

- Most OSes set IOPL = 0
- FWIW the STI / CLI instructions we saw before for setting and clearing the interrupt flag in RFLAGS also are only allowed if CPL <= IOPL
- IOPL doesn't change via a POPFQ unless you are in ring 0

![](../../Files/Attachments/Pasted%20image%2020260201073942.png)

The instructions that uses the DX can specify all `2^16` ports, but the imm8 form can only specify `2^8` ports.

When accessing a 16 and 32 bit IO port the operand size attribute determines the port size. theres an overloaded opcode for 16/32 bit form.

Always if you are in 16 bits its 16 bits, if you are in a 32/64 segment its 32 bit. and you can override it with an operand size instruction prefix which is talked about later.

**![](../../Files/Attachments/Pasted%20image%2020260201074503.png)

same caveat as IN
### Where does on learn about which ports ate which devices ?
this is done by the chipset documentation not the dev manual. the CPU MCH and ICH back in time where separated chip the IO controller hub ICH was the one controlling the IO but now we all of the CPU and MCH have been merged together and a new chip PCH platform controller hub came from the ICH, but in the most recent we get a single package processor SOC. in each case we have to look at the documentation of the specific chip but for the last one its the IO datasheet.

![](../../Files/Attachments/Pasted%20image%2020260205044414.png)

example :
![](../../Files/Attachments/Pasted%20image%2020260201075031.png)
