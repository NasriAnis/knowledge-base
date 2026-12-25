## BIOS lock enable

As we saw earlier [BIOS lock enable (BLE)](BIOS%20lock%20enable%20%28BLE%29.md), we said that if the CPU sees BIOS_CNTL.BIOSWE is set to 0 its going to write BIOSWE = 1 then when the instructions arrives to the ICH or LPC there will be some conditional logic (if someone tries to write BIOSWE = 1 and BIOS_CNTL.BLE is set to 1) then it fires a SMI to the CPU to go into SMM, then there will be a system management handler in SMRAM and it decides whether it will allow the write to proceed or not (if a firmware update occur or writing to non volatile NVRAM maybe it will allows it depends)

on the list of SMI causes we find :

![](../../Files/Attachments/Pasted%20image%2020260221071843.png)

this is what we where looking at. first column is the cause then SCI then SMI then additional enables then where reported.

## How the handler knows the cause

A the SMI handler know what to handler using the :

![](../../Files/Attachments/Pasted%20image%2020260222061320.png)

status bits.

for example there the `BIOSWR_STS` flag will tell it that one of the two there occurred. 

![](../../Files/Attachments/Pasted%20image%2020260222061448.png)
 there are typos in here.
 
![](../../Files/Attachments/Pasted%20image%2020260222061619.png)

lets see where does the TCOBASE is found :
![](../../Files/Attachments/Pasted%20image%2020260222061724.png)

from there we see PMBASE :
![](../../Files/Attachments/Pasted%20image%2020260222061753.png)

The TCO_STS is only written by the hardware and read by the SMI handler.

https://www.youtube.com/watch?v=4jfsm91CS0s

## APM port 0xB2

- the advanced power management port IO port 0xB2 interface

here it is :
![](../../Files/Attachments/Pasted%20image%2020260222062245.png)

when we see this bit for Causes of SMI and SCI table we find :
![](../../Files/Attachments/Pasted%20image%2020260222062335.png)

APM stands for advanced Power Management Interface, this was what intel used before ACPI.

![](../../Files/Attachments/Pasted%20image%2020260222062527.png)

![](../../Files/Attachments/Pasted%20image%2020260222062624.png)

![](../../Files/Attachments/Pasted%20image%2020260222062727.png)

SMIs (in particular port 0xB2) are often used by BIOS vendors as a quasi-SMM-syscall interface.

https://www.youtube.com/watch?v=KqU5cx3EWzk

## FSMIE

- Whenever a flash cycle is done (FSMIE)

it is found in the big list of SMIs :
![](../../Files/Attachments/Pasted%20image%2020260222063348.png)

![](../../Files/Attachments/Pasted%20image%2020260222063432.png)

![](../../Files/Attachments/Pasted%20image%2020260222063452.png)

https://www.youtube.com/watch?v=qSBjvignzR0
### Links from slides:
[https://web.archive.org/web/20221205230647/http://conference.hitb.org/hitbsecconf2014kul/materials/D1T1%20-%20SENTER%20Sandman%20-%20Using%20Intel%20TXT%20to%20Attack%20BIOSes.pdf](https://web.archive.org/web/20221205230647/http://conference.hitb.org/hitbsecconf2014kul/materials/D1T1%20-%20SENTER%20Sandman%20-%20Using%20Intel%20TXT%20to%20Attack%20BIOSes.pdf)

[https://darkmentor.com/timeline.html#SENTER%20Sandman%3A%20Using%20Intel%20TXT%20to%20Attack%20BIOSes](https://darkmentor.com/timeline.html#SENTER%20Sandman%3A%20Using%20Intel%20TXT%20to%20Attack%20BIOSes)

[https://twitter.com/xenokovah/status/650414335815217152?s=21](https://twitter.com/xenokovah/status/650414335815217152?s=21)

### Proof-of-concept

In June 2022 [Takahiro_Haruyama](https://twitter.com/cci_forensics) released a [proof-of-concept](https://github.com/TakahiroHaruyama/SpiMitm) of the FSMIE-based MitM attack like Smite’em at [RECON](https://speakerdeck.com/takahiro_haruyama/detect-me-if-you-can-anti-firmware-forensics). That’s super cool, and not something MITRE would have ever let my research team do ;).

## Periodic SMIs

![](../../Files/Attachments/Pasted%20image%2020260222064124.png)

![](../../Files/Attachments/Pasted%20image%2020260222064136.png)

![](../../Files/Attachments/Pasted%20image%2020260222064245.png)

https://www.youtube.com/watch?v=Ps0HhBTzkP0

these might be beneficial for attackers because They can be used to frequently wake up malware so it gets CPU cycle times to do whatever it wants (e.g. reading/writing memory.)

## Counting SMIs

When SMIs happen we don't even notice this goes under the hood.

![](../../Files/Attachments/Pasted%20image%2020260222064708.png)

the count gives how many SMI have fired.

when looking at the SMIs my laptop did using the command `python chipsec_util.py msr 0x34` :

```
[CHIPSEC] CPU0: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU1: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU2: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU3: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU4: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU5: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU6: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU7: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU8: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU9: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU10: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
[CHIPSEC] CPU11: RDMSR( 0x34 ) = 00000000000029D8 (EAX=000029D8, EDX=00000000)
```

SMI Count: `0x29D8` = 10,712 SMIs
