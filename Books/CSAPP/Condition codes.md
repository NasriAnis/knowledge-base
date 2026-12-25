In addition to the integer registers the CPU maintains a set of single-bit condition code registers, that can be tested to perform conditional branches:
![](../../Files/Attachments/Pasted%20image%2020260721100447.png)


All the arithmetic and logical instructions in figure 3.10 alter these flags, except `leaq` and `not`. For logical operations such as `xor` the carry and overflow flags are set to zero. 

For the shift operations, the carry flag is set to the last bit shifted out, while the overflow flag is set to zero

 the `inc` and `dec` instructions set the overflow and zero flags, but they leave the carry flag unchanged.

---

There exist also other instruction in addition to the ones in figure 3.10 that sets condition codes without altering any other register
![](../../Files/Attachments/Pasted%20image%2020260721104226.png)

from Wikipedia: https://en.wikipedia.org/wiki/TEST_(x86_instruction)

## Using condition codes

Some ways to use the condition code are:
1. set a single byte to 0 or 1 depending on some combination of the condition codes
2. conditionally jump to some other part of the program
3. conditionally transfer data

For the first case :
![](../../Files/Attachments/Pasted%20image%2020260725131953.png)

a set instruction has either one of the low level order single byte register elements or a single byte memory location as its destination. also note that even if the comparison is written between b and a its is really between a and b :
```
int comp(data_t a, data_t b)
a in %rdi, b in %rsi
 comp:
	 cmpq %rsi, %rdi   Compare a:b
	 setl %al          Set low-order byte of %eax to 0 or 1
	 movzbl %al, %eax  Clear rest of %eax (and rest of %rax)
	 ret
```

### Note:
**Signed set-instructions** (test SF, OF, ZF together):
- `setl` / `setnge` → less than (signed)
- `setge` / `setnl` → greater or equal (signed)
- `setg` / `setnle` → greater than (signed)
- `setle` / `setng` → less or equal (signed)

**Unsigned set-instructions** (test CF, ZF instead):
- `setb` / `setnae` → below (unsigned)
- `setae` / `setnb` → above or equal (unsigned)
- `seta` / `setnbe` → above (unsigned)
- `setbe` / `setna` → below or equal (unsigned)

**Signedness-agnostic** (same for both):
- `sete` / `setne` → equal / not equal — these don't tell you signed vs. unsigned at all, since `==` and `!=` work identically either way.
