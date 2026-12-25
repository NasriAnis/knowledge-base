These where create before AMD extension and only work in 32 bits
### sysenter - System Call
- Change CS to value stored in `IA32_sysenter_CS` `MSR` (`0x174`)
- Change SS to value stored in `IA32_SYSENTER_CS` `MSR` (`0x174`) + 8
- Change ESP to value stored in `IA32_SYSENTER_ESP` `MSR` (`0x175`)
- Change `EIP` to value stored in `IA32_SYSENTER_EIP` `MSR` (`0x176`)
### sysexit - System Call Exit
- Change CS to value stored in `IA32_sysenter_CS` `MSR` (`0x174`) + 16
- Change SS to value stored in `IA32_SYSENTER_CS` `MSR` (`0x174`) + 24
- Change ESP to value stored in `ECX`
- Change `EIP` to value stored in `EDX`

![Pasted image 20260119073838](../../Files/Attachments/Pasted%20image%2020260119073838.png)

[Animation video](https://www.youtube.com/watch?v=ns4HePT0oVU)
### From the manual
`sysenter & sysexit` are companion instruction but hey do not constitute a call / return pair, when executing `sysenter` the processor does no save state information for the user code as we saw in the `ESP` and `EIP` 
