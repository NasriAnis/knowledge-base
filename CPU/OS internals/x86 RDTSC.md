Read time stamp counter

TSC is 64 bit counter introduced in the Pentium, to check if it is supported : `CPUID.1:EDX.TSC[bit 4]=1`

when the processor is reset it resets on zero and increment on each clock cycle thereafter.

- the counter also can be read out of `IA32_TIME_STAMP_COUNTER` (`0x10`) `MSR`
- can set bit 2 in control register 4 `CR4` so that only ring 0 can us the instruction
- processors family increment the time stamp counter differently
- VM extensions have special provisions to help hypervisors lie to VMs about RDTSC contents

![](../../Files/Attachments/Pasted%20image%2020260120121922.png)
### Uses for RDTSC
- timing code for performance reasons
- anti debug code which checks for the presence of a debugger by timing its own execution, so it can change  behaviors

## Conclusion

A human stepping through code is easy to detect but analyst grasp the nature of the timing check and work around it.
