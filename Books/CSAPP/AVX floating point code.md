## History
from Pentium/MMX intel and AMD has incorporate media instructions to support graphics and image processing, this allows multiple operations to be performed in a paralleled mode that mean the same operation is performed on a number of different data values in parallel : `single instruction, multiple data SIMD`.

through the year these instructions changed from:
`MMX` -> `SSE` `Streaming SIMD extensions` -> `AVX` `Advanced Vector Extensions`.

In each data is managed inside registers referred as:
- `MM` 64bit for `MMX` 
- `XMM` 128bit for `SSE`
- `YMM` 256bit for `AVX`

Support:
- processors capable of executing x86-64 are compatible with `SSE2` or higher
- x86-64 floating point is based on `SSE` or `AVX`
- `AVX2` has been introduced in 2013 by the i7 processors

GCC generated `AVX2` code when given the command line argument `-mavx2`

Here are the ymm registers : (when operating on scalar data these registers only hold floating point data and only the low-order 32 bits (for float) or 64 bits (for double) are used) :
![](../../Files/Attachments/Pasted%20image%2020260924210550.png)

The assembly code refers to the registers by their SSE XMM register names %xmm0–%xmm15, where each XMM register is the low-order 128 bits (16 bytes) of the corresponding YMM register.
# Floating point movement and conversion operations

![](../../Files/Attachments/Pasted%20image%2020260924211230.png)
(Note M is memory and x is one of the XMM registers)

- These are the instruction on these floating point register
	- when it is between two register data is transferred without conversion 
	- when it is between memory and registers its called scalar instructions rather packed
- These instruction work correctly regardless of [Memory alignment](../../Systems/OS%20concepts/Memory%20alignment.md).

- Scalar
	- both `vmovss` and `vmovsd` are scalar move "s" instructions they operate on a single data value at a time (exactly one floating point number or one double even if XMM is 128 bit wide the rest is ignored).
		- this is used by GCC to move data between registers and memory
		- these instructions are designed to touch only the low 32 bit or 64 bit of XMM slot

```
XMM register (128 bits total):
[ float0 (32 bits) | float1 | float2 | float3 ]
      ↓
   only this part is read
      ↓
Memory destination (M32 = 32-bit memory location):
[ float0 ]
```

- Packed
	- both `vmovaps` and `vmovapd` are packed instruction "p" and move the full XMM register worth of data in one shot.
		- this is used by GCC to move data between same XMM registers
		- In these instruction the letter `a` mean aligned because when transferring between registers there is no way an alignment error occur compared to memory

example:
```
float float_mov(float v1, float *src, float *dst) {
	float v2 = *src;
	*dst = v1;
	return v2;
}
```

```
float float_mov(float v1, float *src, float *dst)
v1 in %xmm0, src in %rdi, dst in %rsi
float_mov:
	vmovaps %xmm0, %xmm1    Copy v1
	vmovss (%rdi), %xmm0    Read v2 from src
	vmovss %xmm1, (%rsi)    Write v1 to dst
	ret                     Return v2 in %xmm0
```

---

Conversion instructions:
![](../../Files/Attachments/Pasted%20image%2020260925221455.png)

# Floating Point code in Procedures
XMM registers are used for passing floating point argument to functions and returning floating point value to them (in x86-64). 

All XMM registers are caller saved since they can be overwritten by the callee. [More on Calling conventions here](../../CPU/x86/x86%20calling%20conventions.md).

# Floating point arithmetic operations
![](../../Files/Attachments/Pasted%20image%2020260926141000.png)

- There are a set of scalar AVX2 floating point instructions that perform arithmetic operations.
- Each instruction has either one or two operands S1, S2 and destination register D 
- The first source can be either an XMM register or a memory location
