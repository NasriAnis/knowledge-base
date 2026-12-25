This is a TLB manipulation for fun and profit, shadow walker is trying to hide memory from a memory scanner. (stealth malware technique / anti memory forensics technique)

this exploits the fact that there can be a different translation for the same virtual memory address stored in the ITLB vs the DTLB, so it can force to be cached in translation.

in order to allow itself to execute normally but fool a scanner reading memory, it needs to differentiate execute accesses (caused by itself), from read/write accesses (caused by a scanner).

in order to do this, it sets the present bit to 0 for the page it is executing on, and then replaces the page fault handler (PFH) with its own code that has special logic to hide from depending if it is him trying to execute or its a scanner that he needs to hide from, so when (#PF) occurs its own code is accessed or read.

the modified PFH examined the EIP which was pushed with the fault state, if EIP is whiting the hidden page, then it is execution by a rootkit, and the page fault handler should map the virtual memory to the correct frame thus filling the ITLB

if the EIP is everywhere else then it is some outside entity and the page should be mapped to any random frame this filling the DTLB with random data

![](../../Files/Attachments/Pasted%20image%2020260130053656.png)
# Defeating
- Check the IDT page fault handler entry to ensure it has not been pointed at a different location than the expected OS page fault handler 
	-  Microsoft PatchGuard does this automatically, but defeating PatchGuard is its own sub-specialty
- Integrity check the memory for the legitimate page fault handler to ensure it isn't subject to an inline hook
- Manually flush the TLB before scanning memory
- Map each physical page of memory to a target virtual memory page and read the page looking for whatever you were looking for in the first place
- Profile paging performance
- Capture memory via DMA/cold-boot attacks which aren't subject to TLB translation 
	- That's more forensically sound in general anyway
