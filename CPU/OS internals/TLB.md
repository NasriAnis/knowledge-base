why we don't stick at 4kB pages and use 1GB, 2MB etc ?

from the Nov 2008 edition of intel Vol 3 section 3.7.3 (not present anymore) :

"A typical example of mixing 4KByte and 4MByte pages is to place the operating system or executives kernel in a large page to reduce TLB misses and thus improve overall system performance"

"The processor maintains 4MByte page entries and 4KByte page entries in separate TLBs. So placing often used code such as the kernel in a large page, frees up 4KByte page TLB entries for application programs and tasks."

it improves performance, like kernel that will not change so putting it in a cache from virtual to physical translation its easily looked up when transitioning from user to kernel space such will doing a syscall.

back to [Paging](Paging.md) we saw the [Wikipedia](https://en.wikipedia.org/wiki/Memory_management_unit) image we saw the TLB.

As we saw in memory hierarchy access ram is more costly than looking at local cache. 
- the idea is that memory accesses will be faster when the hardware does not have to walk from CR3 through all the in-memory page tables.

- By caching a map which describes which linear page corresponds to which physical page the hardware can just use the frame number ORed with the least significant x bits which specifies the offset into the page
	- where x depends on what type of paging layout you are using:
		- 4KB pages x = 12 (2 ** 12 = 4KB)
		- 2MB pages x = 21 (2 ** 21 = 2MB)
		- 4MB pages x = 22
		- 1GB pages x = 30

- the TLB is logically similar to the way that the hidden part of a segment register stores information from a segment register stores the information from a segment descriptor, so that the MMU doesn't have to lookup information from the GDT all the time
- Except its more complicated in that the TLB is a real cache and follows layout like other types of caches. ([4 way set associative](http://csillustrated.berkeley.edu/PDFs/handouts/cache-3-associativity-handout.pdf))

![](../../Files/Attachments/Pasted%20image%2020260129085739.png)

# More about TLB
whenever CR3 is set to a new value (only ring 0 can MOV a value to CR3) then all TLB entries that are not marked as global are flushed.

![](../../Files/Attachments/Pasted%20image%2020260129085914.png)

when the G is set they will survive a context switch, and remain the same in the TLB.

Ring 0 code can also use the INVLPG instruction to invalidate the TLB cache entry for a specified virtual memory address.

there are actually multiple TLBs the newest chips typically have 6:
- 3 x data TLBs (DTLBs) Separate ones for each of the 4KB, 2/4MB, 1GB page sizes
- 2 x instruction TLBs (ITLBs) separate ones for each of the 4KB, 2/4 MB page sizes
- 1 x shared TLB (STLB) aka L2 TLB : shared between ITLB & DTLBs

---
From CPUID.c we can change eax to be equal to 2 and then print out all of the eax, ebx, ecx, edx and look each of the 1 byte values in table 3-12 in the CPUID instruction manual page. [x86 CPUID](../x86/x86%20CPUID.md) , [Source](../../Files/Code/Arch2001/U_CPUID/Source.c) in the U_CPUID folder.

here is the new code :
```
// Created by Xeno Kovah in 2021 for OpenSecurityTraining2 Architecture 2001 class
// This Source Code Form is subject to the terms of 
// the Mozilla Public License, v. 2.0

#include <stdio.h>

#define uint32 unsigned int

extern char is_cpuid_supported();
extern uint32 call_cpuid(uint32 eax_in_val, uint32 ecx_in_val, uint32* eax_out_ptr, uint32* ebx_out_ptr, uint32* ecx_out_ptr, uint32* edx_out_ptr);

void main()
{
	//char id_str[13];
	uint32 ret = 0, eax_in = 0, ecx_in = 0, eax_out = 0, ebx_out = 0, ecx_out = 0, edx_out = 0;
	if (!is_cpuid_supported()) {
		printf("CPUID not supported on this processor. Exiting.");
	}

	/*
	eax_in = 0;
	ret = call_cpuid(eax_in, ecx_in, &eax_out, &ebx_out, &ecx_out, &edx_out);
	//printf("call_cpuid returned %d", ret);
	//printf("Maximum Input Value for Basic CPUID Information = %d\n", eax_out);
	//memcpy(&(id_str[0]), &ebx_out, 4);
	//memcpy(&(id_str[4]), &edx_out, 4);
	//memcpy(&(id_str[8]), &ecx_out, 4);
	//id_str[12] = 0;
	//printf("Identity string = %s\n", id_str);

	//Print off some misc security-relevant feature bits
	eax_in = 7;
	ecx_in = 0;
	ret = call_cpuid(eax_in, ecx_in, &eax_out, &ebx_out, &ecx_out, &edx_out);
	// SGX support is bit 2 of EBX
	if ((ebx_out >> 2) & 1) printf("Processor supports SGX\n");
	else printf("Processor doesn't support SGX\n");
	// SMEP support is bit 7 of EBX
	if ((ebx_out >> 7) & 1) printf("Processor supports SMEP\n");
	else printf("Processor doesn't support SMEP\n");
	// SMAP support is bit 20 of EBX
	if ((ebx_out >> 20) & 1) printf("Processor supports SMAP\n");
	else printf("Processor doesn't support SMAP\n");

	//Print off some misc feature bits
	eax_in = 0x80000008;
	ecx_in = 0;
	ret = call_cpuid(eax_in, ecx_in, &eax_out, &ebx_out, &ecx_out, &edx_out);
	////The physical address width, MAXPHYADDR, is reported by CPUID.80000008H:EAX[bits 7:0]
	printf("MAXPHYADDR = %d\n", eax_out & 0xFF);
	*/

	//Print some TLB/cache info
	eax_in = 0x02;
	ecx_in = 0;
	ret = call_cpuid(eax_in, ecx_in, &eax_out, &ebx_out, &ecx_out, &edx_out);
	printf("CPUID 2 output: eax = 0x%08x\n", eax_out);
	printf("CPUID 2 output: ebx = 0x%08x\n", ebx_out);
	printf("CPUID 2 output: ecx = 0x%08x\n", ecx_out);
	printf("CPUID 2 output: edx = 0x%08x\n", edx_out);

	// Break down into individual bytes for Table 3-12 lookup
	printf("\nIndividual byte values (look up in Table 3-12):\n");
	printf("EAX bytes: 0x%02x 0x%02x 0x%02x 0x%02x\n", 
	       (eax_out & 0xFF), 
	       ((eax_out >> 8) & 0xFF), 
	       ((eax_out >> 16) & 0xFF), 
	       ((eax_out >> 24) & 0xFF));
	printf("EBX bytes: 0x%02x 0x%02x 0x%02x 0x%02x\n", 
	       (ebx_out & 0xFF), 
	       ((ebx_out >> 8) & 0xFF), 
	       ((ebx_out >> 16) & 0xFF), 
	       ((ebx_out >> 24) & 0xFF));
	printf("ECX bytes: 0x%02x 0x%02x 0x%02x 0x%02x\n", 
	       (ecx_out & 0xFF), 
	       ((ecx_out >> 8) & 0xFF), 
	       ((ecx_out >> 16) & 0xFF), 
	       ((ecx_out >> 24) & 0xFF));
	printf("EDX bytes: 0x%02x 0x%02x 0x%02x 0x%02x\n", 
	       (edx_out & 0xFF), 
	       ((edx_out >> 8) & 0xFF), 
	       ((edx_out >> 16) & 0xFF), 
	       ((edx_out >> 24) & 0xFF));
}
```

If you have a Linux system use this .s file
```
# Created by Xeno Kovah in 2021 for OpenSecurityTraining2 Architecture 2001 class
# Converted to GAS syntax for Linux

.global is_cpuid_supported
.global call_cpuid

.text

is_cpuid_supported:
    # The ID flag (bit 21) in the RFLAGS register indicates CPUID support
    pushfq                      # Save RFLAGS to stack
    mov (%rsp), %r15            # Store original flags in r15
    btsq $21, (%rsp)            # Set bit 21
    jnc try_write_rflags        # If original bit 21 was zero, jump
    btrq $21, (%rsp)            # Else reset bit 21
try_write_rflags:
    popfq                       # Try to write the change
    
    mov $1, %rax                # Presume success
    
    pushfq                      # Save RFLAGS again
    cmp %r15, (%rsp)            # Compare current and original flags
    jnz cleanup                 # If different, we changed ID flag
    mov $0, %rax                # Else CPUID not supported
cleanup:
    mov %r15, (%rsp)            # Restore original RFLAGS
    popfq                       # Write back and balance stack
    ret

call_cpuid:
    # Linux x86-64 calling convention:
    # rdi = eax_in_val, rsi = ecx_in_val, rdx = eax_out_ptr
    # rcx = ebx_out_ptr, r8 = ecx_out_ptr, r9 = edx_out_ptr
    
    push %rbx                   # Save rbx (callee-saved)
    
    mov %rdi, %r10              # eax_in_val
    mov %rsi, %r11              # ecx_in_val
    mov %rdx, %r12              # eax_out_ptr
    mov %rcx, %r13              # ebx_out_ptr
    mov %r8, %r14               # ecx_out_ptr
    mov %r9, %r15               # edx_out_ptr
    
    mov %r10, %rax              # Load eax input
    mov %r11, %rcx              # Load ecx input
    cpuid
    
    mov %eax, (%r12)            # Store eax output
    mov %ebx, (%r13)            # Store ebx output
    mov %ecx, (%r14)            # Store ecx output
    mov %edx, (%r15)            # Store edx output
    
    pop %rbx                    # Restore rbx
    xor %rax, %rax              # Return 0
    ret
```

output :
```
debian@debian:~/arch2001_x86-64_os_internals_code_for_class/U_CPUID$ gcc Source.c myasmGAS.s -o TLB
myasmGAS.s: Assembler messages:
myasmGAS.s: Warning: end of file not at end of a line; newline inserted
debian@debian:~/arch2001_x86-64_os_internals_code_for_class/U_CPUID$ ./TLB
CPUID 2 output: eax = 0x05b0b101
CPUID 2 output: ebx = 0x005657f0
CPUID 2 output: ecx = 0x00000000
CPUID 2 output: edx = 0x2cb4307d

Individual byte values (look up in Table 3-12):
EAX bytes: 0x01 0xb1 0xb0 0x05
EBX bytes: 0xf0 0x57 0x56 0x00
ECX bytes: 0x00 0x00 0x00 0x00
EDX bytes: 0x7d 0x30 0xb4 0x2c
```

from the manual:
#### INPUT EAX = 02H: TLB/Cache/Prefetch Information Returned in EAX, EBX, ECX, EDX [¶](https://www.felixcloutier.com/x86/cpuid#input-eax-=-02h--tlb-cache-prefetch-information-returned-in-eax--ebx--ecx--edx)

When CPUID executes with EAX set to 02H, the processor returns information about the processor’s internal TLBs, cache, and prefetch hardware in the EAX, EBX, ECX, and EDX registers. The information is reported in encoded form and fall into the following categories:

- The least-significant byte in register EAX (register AL) will always return 01H. Software should ignore this value and not interpret it as an informational descriptor.

- The most significant bit (bit 31) of each register indicates whether the register contains valid information (set to 0) or is reserved (set to 1).

- If a register contains valid information, the information is contained in 1 byte descriptors. There are four types of encoding values for the byte descriptor, the encoding type is noted in the second column of [Table 3-12](https://www.felixcloutier.com/x86/cpuid#tbl-3-12). Table 3-12 lists the encoding of these descriptors. Note that the order of descriptors in the EAX, EBX, ECX, and EDX registers is not defined; that is, specific bytes are not designated to contain descriptors for specific cache, prefetch, or TLB types. The descriptors may appear in any order. Note also a processor may report a general descriptor type (FFH) and not report any byte descriptor of “cache type” via CPUID leaf 2.
#### For our output:
- The least-significant byte (byte 0) of register EAX is set to 01H. This value should be ignored.

- The most-significant bit of all four registers (EAX, EBX, ECX) is set to 0, indicating that each register contains valid 1-byte descriptors. compared to EDX.

- Bytes 1, 2, and 3 of register EAX indicate that the processor has:
	- B1H - TLB - Instruction TLB: 2M pages, 4-way, 8 entries or 4M pages, 4-way, 4 entries.
	- B0H - TLB - Instruction TLB: 4 KByte pages, 4-way set associative, 128 entries.
	- 05H - TLB - Data TLB1: 4 MByte pages, 4-way set associative, 32 entries.

- Bytes 0, 1, 2, and 3 of register ECX indicate that the processor has:
	-  00H - NULL descriptor.
	- 00H - General - Null descriptor, this byte contains no information.

- Bytes 0, 1, 2, and 3 of register EBX indicate that the processor has:
	- 00H - NULL descriptor.
	- 56H - TLB - Data TLB0: 4 MByte pages, 4-way set associative, 16 entries.
	- 57H - TLB - Data TLB0: 4 KByte pages, 4-way associative, 16 entries.
	- F0H - Prefetch - 64-Byte prefetching.

- Bytes 0, 1, 2, and 3 of register EDX indicate that the processor has:
	-  0x7d = L2 cache: 2 MB, 8-way set associative, 64-byte line size
	- 0x30 = L1 Instruction cache: 32 KB, 8-way set associative, 64-byte line size
	- 0xb4 = TLB: Data TLB1: 4 KByte pages, 4-way associative, 256 entries
	- 0x2c = L1 Data cache: 32 KB, 8-way set associative, 64-byte line size

#### Complete Summary of Your Processor's TLB/Cache Configuration:
TLBs (Translation Lookaside Buffers):

Instruction TLBs:
- 2MB pages, 4-way, 8 entries OR 4MB pages, 4-way, 4 entries (0xB1)
- 4KB pages, 4-way, 128 entries (0xB0)

Data TLBs:
- 4MB pages, 4-way, 32 entries (0x05)
- 4MB pages, 4-way, 16 entries (0x56)
- 4KB pages, 4-way, 16 entries (0x57)
- 4KB pages, 4-way, 256 entries (0xB4)

#### Caches:
L1 Instruction Cache:
- 32 KB, 8-way set associative, 64-byte line size (0x30)

L1 Data Cache:
- 32 KB, 8-way set associative, 64-byte line size (0x2C)

*L2 Cache:
- 2 MB, 8-way set associative, 64-byte line size (0x7D)
#### Prefetch:
- 64-byte prefetching (0xF0)
