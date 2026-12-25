# Lab Instructions:

1. Go update your U_CPUID lab to print out:
    - MAXPHYADDR: CPUID input EAX = 80000008 -> output EAX bits [7:0].
    - MAXLINADDR: CPUID input EAX = 80000008 -> output EAX bits [15:8]. I didn’t actually find a name for this, so I just made up MAXLINADDR.
---
A new program that prints both:
```
#include <stdio.h>
#include <stdint.h>

int main() {
    uint32_t eax, ebx, ecx, edx;
    uint32_t leaf = 0x80000008;

    // Execute CPUID with EAX = 80000008h
    __asm__ __volatile__(
        "cpuid"
        : "=a" (eax), "=b" (ebx), "=c" (ecx), "=d" (edx)
        : "a" (leaf)
    );

    // Extract the bits as requested
    // MAXPHYADDR: EAX bits [7:0]
    uint8_t max_phy_addr = eax & 0xFF;
    
    // MAXLINADDR: EAX bits [15:8]
    uint8_t max_lin_addr = (eax >> 8) & 0xFF;

    printf("--- CPU Address Size Parameters ---\n");
    printf("MAXPHYADDR (Physical Address Bits): %u\n", max_phy_addr);
    printf("MAXLINADDR (Linear Address Bits):   %u\n", max_lin_addr);

    return 0;
}
```

my output :
```
debian@debian:~/arch2001_x86-64_os_internals_code_for_class/U_CPUID$ gcc Source2.c -o MAXPHYSADDR
debian@debian:~/arch2001_x86-64_os_internals_code_for_class/U_CPUID$ ./MAXPHYSADDR
--- CPU Address Size Parameters ---
MAXPHYADDR (Physical Address Bits): 36
MAXLINADDR (Linear Address Bits):   48
```

#lab
