[ost2 course](https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1/block-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1+type@sequential+block@bc20c6facc324d8ba6a00256094a41ef/block-v1:OpenSecurityTraining2+Arch2001_x86-64_OS_Internals+2024_v1+type@vertical+block@b697a2c3fdf84c45bd169a9675a71649)

After using CPUID to know what features your cpu have, how can you enable it. that using MSRs after checking if they are compatible.

`MSRs` provide a way on intel systems to support an every increasing number of features flags.

the list is very big and can be found in the intel manual volume 4. 

For historical reasons beginning from the Pentium 4 these architectural `MSRs` were given the prefix `IA32_` , so just because it says this it doesn't mean its restricted to 32 bit execution.

To read these specific models specific registers:
### `RDMSR` - read `MSR`
Executable in privileged elite in kernel mode not user space mode.

![Pasted image 20260107174403](../../Files/Attachments/Pasted%20image%2020260107174403.png)

ecx holds the source MSR to be read from, edx and eax hold the *output value* read from it (rdmsr)
### WRMSR - write MSR
this is ho an OS can configure security features or system features. in kernel space.

![Pasted image 20260107174730](../../Files/Attachments/Pasted%20image%2020260107174730.png)

ecx holds the MSR to write to, `edx` and `eax` hold the input value to be written to it (wrmsr)

![Pasted image 20260107174837](../../Files/Attachments/Pasted%20image%2020260107174837.png)
the `IA32_EFER` is an MSR extended features enables.

bit gives us if something is enable or not.

when looking at [Processor modes](Processor%20modes.md) we find that these bits in the table are the ones that make the operating mode change.

this msr is only available if CPUID the two comment returns 1
![Pasted image 20260107175440](../../Files/Attachments/Pasted%20image%2020260107175440.png)

if we return to CPUID we find that the bit comment we have seen earlier if these two are available

so we conclude that for an MSR to execute we need first a confirmation that the mode exists and that using the CPUID.
