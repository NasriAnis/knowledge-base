For a computer to access better and faster memory the address to be accesses should be aligned:
- **4-byte aligned** = the address is divisible by 4 (e.g., 0x1000, 0x1004, 0x1008...)
- **8-byte aligned** = the address is divisible by 8 (e.g., 0x1000, 0x1008, 0x1010...)

So a piece of data is N byte aligned if its starting address is a multiple of N.

But how can we say if a data structure is correctly aligned, this depend on the size of the data structure:
- A 1-byte value (`char`) → aligned to any address (1 always divides any address)
- A 4-byte value (`int`, `float`) → address must be a multiple of 4
- An 8-byte value (`double`, `long`) → address must be a multiple of 8
- A 16-byte value (SSE/XMM register-width data) → address must be a multiple of 16

---

Structure example:
```
struct Example {
    char a;      // 1 byte
    int b;       // 4 bytes
    char c;      // 1 byte
    double d;    // 8 bytes
};
```

Each member must start at an address that's a multiple of its own size if not so the compiler insert padding, and the whole struct size gets rounded up to be a multiple of its largest member's alignment.

You might expect this to be `1 + 4 + 1 + 8 = 14` bytes. It's actually **24 bytes**. Here's why, laid out by address (assuming the struct starts at address 0):

|Offset|Content|Notes|
|---|---|---|
|0|`a` (char)|1 byte, any address is fine|
|1–3|**padding**|`b` needs offset divisible by 4, so 3 bytes wasted|
|4–7|`b` (int)|offset 4, divisible by 4 ✓|
|8|`c` (char)|1 byte, fine|
|9–15|**padding**|`d` needs offset divisible by 8, so 7 bytes wasted|
|16–23|`d` (double)|offset 16, divisible by 8 ✓|

---

Why the computers need this alignment ?

because memory isn't read byte by byte but in fixed size chunks of a fixed width (4 bytes, 8 bytes or full cache line 64 bytes) this is how the CPU memory bus are physically wired to transfer in a single electrical transaction.

---

Concretely:

Imagine memory is organized into 4-byte "slots":

```
Slot 0: bytes 0,1,2,3
Slot 1: bytes 4,5,6,7
Slot 2: bytes 8,9,10,11
```

If you want to read a 4-byte `int` that starts at address 4 (aligned), the CPU asks for "slot 1" — **one** memory transaction, done.

But if your `int` starts at address 6 (misaligned), it spans the _end_ of slot 1 (bytes 6,7) and the _start_ of slot 2 (bytes 8,9). The hardware physically cannot fetch that in one transaction — it must:
1. Fetch slot 1, extract bytes 6-7
2. Fetch slot 2, extract bytes 8-9
3. Glue the two halves together internally

## Stack alignment and padding

in memory data is usually stored at addresses that satisfy certain boundary 1byte, 2byte, 4byte, 8byte, 16byte... the padding is the extra unused bytes inserted by the compiler to ensure proper alignment.

for example if something is 16bit aligned it must start at an address that is multiple of 2:
```
0x...00  OK
0x...02  OK
0x...04  OK
0x...06  OK
0x...01  NOT OK
0x...03  NOT OK
```

Example in 2byte alignment:
a 2bytes = 16bits short must be stored at an address divisible by 2 if the rsp is at 0x1003 the compiler inserts a 1byte padding so that the 2byte short is stored at 0x1004.

in 16byte alignment data start at address divisible by 16:
```
0x...00   OK
0x...10   OK
0x...20   OK
0x...30   OK

0x...08   NOT OK
0x...18   NOT OK
```

this is because SSE, AVX, and stack frames often require the stack pointer **RSP** to be aligned to 16 bytes before a `call`.

before calling a function the system v requires that the rsp is at a 16byte aligned address however when the call execute it takes 8bytes so inside the function that is called the stack becomes misaligned, so the function must move RSP by another 8 (mod 16) to realign it: usually `push rbp` does that, otherwise the prologue uses e.g. `sub rsp, 8` / `sub rsp, 24` (an odd multiple of 8). `sub rsp, 16` alone would keep it misaligned.

To keep variables or the stack at the required alignment boundary:
- **Compiler inserts padding between variables in structs**
- **The function prologue adds padding to keep RSP aligned**
- **Stack frames may include unused bytes only for alignment**
### Calculations
If an object has alignment **A**, then its address must satisfy:
	Address mod  A = 0
for example : - 16-byte alignment → address % 16 = 0 / - 8-byte alignment → address % 8 = 0

to calculate padding:
	padding = (A− (current_address mod A)) mod A
	
### Example:
`sub rsp, 24`
Why 24?  
Because:
- The function needs locals (e.g., 8 + 8 + 4 bytes)
- Plus padding to restore 16-byte alignment
