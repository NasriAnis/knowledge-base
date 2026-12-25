Hexadecimals is the best way to read binary data and its for this that it is used.

![](../../Files/Attachments/Pasted%20image%2020260425095406.png)

we can see from this picture that `b1111` maps to `0xf` and that `b11110000` maps to `0xf0`, we notice that a pattern forms every 4 bits maps to the same hex. From there it is simpler to translate the binary into hex or vice versa.

## Size of a hex number

every digit of a hex is 4 bits, so for a 32 bits hex is composed of 8 hex digits.

## Is a hex number negative?

look first if the operation is signed or unsigned like there [x86 IMUL MUL](../../CPU/x86/x86%20IMUL%20MUL.md) if its signed + or - or unsigned only +
### example:
If the MSB = 0 → **positive**  
If the MSB = 1 → **negative**

lets take 0x84 that is 8bit
	If it's an **unsigned** value
	`0x84 = 132` → **positive**.
	
	If it's a **signed 8-bit** value (two’s complement)
	Range: −128 to +127
	
	`0x84` in binary: `1000 0100`  
	MSB = 1 → **negative**
	
	So **as an 8-bit signed value**, yes:
	
	**0x84 is negative**
	Let’s find the actual number:
	1. Invert bits:  
	    `1000 0100` → `0111 1011`
	2. Add 1:  
	    `0111 1011 + 1 = 0111 1100` (0x7C)
	3. Convert to decimal:  
	    `0x7C = 124`
	
	So the value is:
	**0x84 (signed 8-bit) = −124**

what about 0x84 that is 32bit
	Value: **0x84** → becomes **0x00000084** in 32-bit
	
	Binary (32-bit MSB starts with 0):  
	`00000000 00000000 00000000 10000100`
	
	- MSB = **0** → **positive**

So as **32-bit signed**,  
➡️ **0x84 = +132**
