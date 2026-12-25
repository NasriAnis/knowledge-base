As we saw processor execution mode in Arch 2001 [Processor modes](../OS%20internals/Processor%20modes.md) :
![Pasted image 20260107170833](../../Files/Attachments/Pasted%20image%2020260107170833.png)

we dived into all of 64 bit mode, compatibility mode and protected mode. In this class we will dive into Real mode (firmwares) and system management mode (set up by firmwares).

learning path :
![](../../Files/Attachments/Pasted%20image%2020260202164247.png)

Intel HotChips presentation: [https://www.youtube.com/watch?v=QPHlXbDmIbU](https://www.youtube.com/watch?v=QPHlXbDmIbU)

## Attacker motivation and capabilities

example video : https://www.youtube.com/watch?v=3byNNUReyvE&t=768s

CIH Virus: [http://en.wikipedia.org/wiki/CIH_(computer_virus)](http://en.wikipedia.org/wiki/CIH_\(computer_virus\))

Mebromi in-the-wild BIOS infection: [http://www.webroot.com/blog/2011/09/13/mebromi-the-first-bios-rootkit-in-the-wild/](http://www.webroot.com/blog/2011/09/13/mebromi-the-first-bios-rootkit-in-the-wild/)

Windows protection against DMA : https://learn.microsoft.com/en-us/windows/security/hardware-security/kernel-dma-protection-for-thunderbolt

Since the firmware is the most privileged code in a system and the one that is the most difficult to secure it could be the scope of attackers.

![](../../Files/Attachments/Pasted%20image%2020260202165831.png)

when it comes to detect malicious softwares one of the levels is not as the others Boot loader, OSes, applications just lives in SSDs, in the other hand firmware just lives inside flash chips and nonvolatile.

Even trying to detect this software (firmware) you could (hope) to find something in the boot loader by doing hardware firmware forensics but its impossible to find malicious softwares in the firmware level.

Today the only way to detect or mitigate infections down at the firmware level is to physically attach to the flash chip and read , write the content. Even if a malware is found it is very time costly to recover from it.
### Why do someone want to hack the BIOS ? 
First it is a free pass for persistence forever and because very few organizations are checking the BIOS so if someone gets a foothold there its likely to be for years. Low level code initialize the system so the lower the attacker goes the more powerful he is.

Hacking the BIOS Gives a way to step to other part like SMM, kernel or other portion of the system Where interesting stuff occurs like keystrokes. applications data etc
### What can an attacker do at a BIOS level ?
At the BIOS level an attacker could do everything the hardware let them because they have full power over the system.

- firmware corruption as `CIH` virus
- BIOS backdoor from the BIOS to the boot loader to the OS to the application level as `Mebromi` malware
- Capturing full disk encryption
- Infect VMs

![](../../Files/Attachments/Pasted%20image%2020260202172709.png)

- DMA (direct memory access) capable peripherals : present in the PCIE bus which are capable of accessing the memory directly if not protected. https://x-heep.readthedocs.io/en/latest/Peripherals/DMA.html
- VMM : virtualization where bare metal virtual machine
- SMM : system management mode, could be deprivileged
- STM : SMI transfer monitor could be between SMM and BIOS not use typically
- CSME : Management engine
- BIOS : loads everything down

The smaller the ring the Higher the privilege.

The Intel VT-d (IOMMU) is made to protected the lower privileges (beginning from the BIOS) from higher one and depending on the configuration of your computer this one could be higher or lower. For example if the VT-d is not protecting the BIOS the DMA could infect the memory of the BIOS as the system is booting.

Researchers has found that even using the Intel VT-d theres is a Hardware bug (in some hardware when hardware debugging is on) that could make an attacker jump from CSME to the BIOS.

With VMM Windows uses secure launch Intel TXT (trusted execution technology) with VT-d, relaunch the system to a clean state. With an SMM depriviligation since SMM could defeat the intel TXT.
### Architectural privileged VS Implemented privilege
Architecturally a vendor maker like intel might add some defensive technology but its the responsibility of software makers to adopt them, like for VT-d even if it is available most don't implement it.

Actually rings levels are not the best way to convey what has what capabilities on the system.

Regarding the point about CSME probably being able to bypass Intel VT-d, Positive Technologies researcher Mark Ermolov did eventually [show that](https://twitter.com/_markel___/status/1443758966916386817?s=21) for [certain systems](https://twitter.com/_markel___/status/1445877928693153800).

Intel on IOMMU for DMA : https://www.intel.com/content/dam/develop/external/us/en/documents/intel-whitepaper-using-iommu-for-dma-protection-in-uefi-820238.pdf
