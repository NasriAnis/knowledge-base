this is the idea that although we have a 64 bit system in reality we cant use all the bits.

![](../../Files/Attachments/Pasted%20image%2020260128074418.png)

the idea is that this address base 64 bit, is divided such as the upper and lower most ranges are valid and the middle invalid.

as we have seen even thought we have a 64 bit system current processors cant actually use a 64 bit linear address space or a 64 bit physical address space, intel processors support 57 linear to 52 physical.

a canonical address is one which the upper N unused bits must always be 0 or 1 depending on your processor capabilities (if it is 57 -> 52 then all bits above 57 are zero or one), the processor sign extended the most significant bit of the linear address space to the upper N unused bits

from the manual:
" A linear address is 48 bit canonical if bits 63:47 of the address are identical. Similarly, an address is 57 bit canonical if bis 63:56 of the address are identical. Any linear address is that 48 bit canonical is also 57 bit canonical."

### 48 bit canonical addresses
if the linear address space is 48 bits then that means bits `[63:47]` must all be the same

the processor sign extends bit 47 to yield two ranges:
- 0x00000000 ' 00000000 - 0x00007FFF ' FFFFFFFF -> from 0 to 0b11111111111111111111111111111111111111111111111 46th bit set to 1
- 0xFFFF8000 ' 00000000 - 0xFFFFFFFF ' FFFFFFFF -> from 0b1111111111111111100000000000000000000000000000000000000000000000 47th bit set to 1 to 0b11111111111111111111111111111111111111111111111111111111111111111

![](../../Files/Attachments/Pasted%20image%2020260128080207.png)

### 57 bit canonical address
in the same way if linear address space is 57 bits then that means bits `[63:56]` must all be the same

the processor sing extends bit 56 to yield two ranges:
- 0x00000000 00000000 - 0x00FFFFFF FFFFFFFF
- 0xFF000000 00000000 - 0xFFFFFFFF FFFFFFFF

![](../../Files/Attachments/Pasted%20image%2020260128080614.png)

wider ranges
# non canonical error
attempts to access non canonical linear addresses leads to a general protection (#GP) fault

causing (#GPs) throught non canonical access at opportune times has been implicated in a few interesting vulnerabilities in multiple systems:
- [CVE-2012-0217](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2012-0217) / [CERT VU#649219](https://www.kb.cert.org/vuls/id/649219) - “SYSRET” vulnerability [video](https://youtu.be/eItru07D3aE?t=20), [whitepaper](https://web.archive.org/web/20210203161645/https://media.blackhat.com/bh-us-12/Briefings/Wojtczuk/BH_US_12_Wojtczuk_A_Stitch_In_Time_WP.pdf), [slides](https://web.archive.org/web/20160310171652/https://media.blackhat.com/bh-us-12/Briefings/Wojtczuk/BH_US_12_Wojtczuk_A_Stitch_In_Time_Slides.pdf)
- [CVE-2018-19965](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2018-19965) - “POP SS” vulnerability [whitepaper](https://everdox.net/popss.pdf)

![](../../Files/Attachments/Pasted%20image%2020260128080924.png)
interrupt 13
# key takeway
most OSes place the kernel space at the top and user space at the bottom:
![](../../Files/Attachments/Pasted%20image%2020260128081009.png)

the top bits gives us a hint if we are at user-space if 0 or kernel space if F.
