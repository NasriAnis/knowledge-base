## SMI_LOCK and SMM_BWP

video : https://www.youtube.com/watch?v=ozkVzf_MgV0

What an attacker can do to defeat BIOS lock enable :

![](../../Files/Attachments/Pasted%20image%2020260219065026.png)

#### SMM_BWP
The BWP provides the ability to ensure that BIOS region may only be written when all processors are in SMM and BIOSWE is enabled. This is a defense when an attacker is at kernel space and wanna escalate to BIOS. In the 100 series the name changed to InSMM.STS
#### SMI_LOCK
We saw that BIOSWE set to 0 depends on the SMI firing and then the code in system management mode rewriting the BIOSWE to 0, so if the SMI is disabled never fires then there will be no opportunity to write it back to 0.

A lock bit has been added to prevent this from occurring

![](../../Files/Attachments/Pasted%20image%2020260219070234.png)

in the 5 series chipset :

![](../../Files/Attachments/Pasted%20image%2020260219070330.png)

in the 100 series :

![](../../Files/Attachments/Pasted%20image%2020260219070351.png)

![](../../Files/Attachments/Pasted%20image%2020260219070414.png)
#### Intel BIOS guard
this is mostly private documentation :

![](../../Files/Attachments/Pasted%20image%2020260219070531.png)
(marketing picture)

update to the BIOS can only occur via an authenticated code module, code signed by intel.

## TCO_LOCK

![](../../Files/Attachments/Pasted%20image%2020260219071331.png)

Another form of SMI suppression is called TCO_LOCK (Total Cost Of Ownership), This TCO has been used for a lot of miscellaneous functionality like detection of intrusion...

there is a way to set the SMI_EN.TCO_EN to zero that causes suppression of TCO SMIs and it turns out that the hardware used for TCO is also used for the BIOSLE. 

A TCO_LOCK exist to prevent that.

![](../../Files/Attachments/Pasted%20image%2020260219071416.png)

this is the case for the Dell Optiplex 7010 !

TCO_EN and TCO_LOCK :

![](../../Files/Attachments/Pasted%20image%2020260219071634.png)

## SENTER Sandman

![](../../Files/Attachments/Pasted%20image%2020260220043723.png)

Another attack the SENTER Sandman attack, this uses TXT in order to suppress SMIs.

TXT is supposed to be a defensive technology but since the attacker want something that can suppress SMI it does hit the bell.

A counter measure is to use BIOS GUARD if it is not an authenticated module running in SMM you don't get to write to the BIOS. 

Another way is launch control policy that are restrictions.

## Speed Racer

![](../../Files/Attachments/Pasted%20image%2020260220045105.png)

This is a hardware race condition In intel.

![](../../Files/Attachments/Pasted%20image%2020260220045124.png)

PR doesn't protect NVRAM variables.
#### How it works
This is done by doing race conditions by multiple CPUs (cores), before firing the go to write to the BIOS the BIOSWE have to be set to 1 so another core sends a BIOSWE to the LPC and SPI HW that fires an SMI to his CPU, the CPU that sent the request will go into SMM but the processors do not all enter SMM at exactly the same time and before BIOSWE is written back to 0 another CPU sends a FGO = 1 (this CPU is not in SMM) and suddenly its SPI write transaction works and proceeds to the SPI flash chip.

SMM_BWP helps because even if the CPU won the race and SMM_BWP was set the hardware will recognize that the CPU is not in SMM mode he is not allowed.

Blog : https://www.welivesecurity.com/2018/09/27/lojax-first-uefi-rootkit-found-wild-courtesy-sednit-group/
