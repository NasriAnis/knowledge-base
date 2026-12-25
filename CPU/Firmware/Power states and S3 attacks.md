## ACPI power states

Somehow on some systems going to sleep must clear lock bits and sometimes vendors must forget to re-set them upon wake.

To understand how this work lets talk about ACPI the Advanced Configuration and Power Interface, this coordinate how to put the system into low power states and bring it back up into a higher power state, which involves the coordination between the operating system and the firmware

![](../../Files/Attachments/Pasted%20image%2020260227054756.png)

lets talk about S3 mode, it is more efficient to power off the transistor inside the chips that are not in use this will give more longer battery life.

in one of intel books about AMT Active Management Technology what we know now as Management Engine 

![](../../Files/Attachments/Pasted%20image%2020260227055250.png)

when closing the lid :
![](../../Files/Attachments/Pasted%20image%2020260227055307.png)

This when the ME is off :
![](../../Files/Attachments/Pasted%20image%2020260227055335.png)

## Entering low power states

Power planes and wells :
![](../../Files/Attachments/Pasted%20image%2020260227055617.png)

the planes are what pass power to the chip and the wells are what the HW chunks use to take power from it. if the first power plane goes down then the HW chunks connected to it will all go down.

you can think of it every power plane turn off depending on the mode the computer is in S3 S1 etc

![](../../Files/Attachments/Pasted%20image%2020260227055923.png)

from the ACPI specs :
![](../../Files/Attachments/Pasted%20image%2020260227060013.png)

To enter sleep `SLP_TYPx` has to be equal to s3 and `SLP_EN` has to be set.

from intel :
![](../../Files/Attachments/Pasted%20image%2020260227060136.png)

looking at `SLP_TYP` :
![](../../Files/Attachments/Pasted%20image%2020260227060218.png)

we see also that these bits are only reset by `RTCRST`, 
![](../../Files/Attachments/Pasted%20image%2020260227060449.png)

this is the return of `RTC`/`CMOS` supported by the coin cell battery, it also keep the `PM1_CNT` and thus the `SLP_TYP` set even when other registers lose power.

so it mean unless the battery dies the `SLP_TYP` etc doesn't reset when going to sleep.

![](../../Files/Attachments/Pasted%20image%2020260227060833.png)

## Lock bits around sleep

Now we will see how some lock bits we saw previously can be reset at reboot time. 
### BLE lock
Starting with BIOS Lock Enable BLE it is locked down until it reboots but how exactly does that happen. 

![](../../Files/Attachments/Pasted%20image%2020260227061108.png)

we see that it can only be cleared upon a PLTRST :

![](../../Files/Attachments/Pasted%20image%2020260227061231.png)

Lets look at CF9 :

![](../../Files/Attachments/Pasted%20image%2020260227061412.png)
### SMI lock

same thing :

![](../../Files/Attachments/Pasted%20image%2020260227061643.png)
### PLTRST Platform Reset
platform reset is just a signal that is going to be asserted upon reset but that reset could be something like a reset with a hard reset etc

## FLOCKDN, D_LCK and others

https://www.youtube.com/watch?v=jUC1pUA0mdc

https://www.youtube.com/watch?v=LGvSLGfX8p8

https://www.youtube.com/watch?v=_kxer9QolQM

## Attacking UEFI S3 resume

https://www.youtube.com/watch?v=6TdAggGGMEI&t=5s

## Lab: S3 resume boot script

### Chipsec

1. Run “_python chipsec_main.py -m common.uefi.s3bootscript_” and examine the output.

[Chipsec documentation about the common.uefi.s3bootscript module.](https://chipsec.github.io/modules/chipsec.modules.common.uefi.s3bootscript.html)

**Note**: If you see an output such as “Warning: S3 Boot Script not found”, this _might_ mean that the system is properly storing the S3 resume script in a lockbox. A good article on drilling down into trying to understand if the S3 resume script is in a lockbox on a UEFI system is [this one](https://www.sentinelone.com/labs/adventures-from-uefi-land-the-hunt-for-the-s3-boot-script/) by Assaf Carlsbad. We will go into this sort of information more in a future Arch4021 UEFI-focused class, but you can dig into it (and see some of the material reiterated from this class) until then.

## Research

You are now better-qualified to understand the following research:

### “Attacks on UEFI security, inspired by Darth Venamis’s misery and Speed Racer” by Rafal Wojctzuk and [Corey Kallenberg](https://twitter.com/CoreyKal)

[Darth Venamis whitepaper](https://bromiumlabs.files.wordpress.com/2015/01/venamis_whitepaper.pdf)  
[Speed Racer whitepaper](https://bromiumlabs.files.wordpress.com/2015/01/speed_racer_whitepaper.pdf)  
[CCC 2014 (31C3) Slides](https://bromiumlabs.files.wordpress.com/2015/01/attacksonuefi_slides.pdf)  
[CCC 2014 (31C3) Video](https://www.youtube.com/watch?v=k7MEYMFN54o)

### “Exploiting UEFI boot script table vulnerability” and “Breaking UEFI security with software DMA attacks” by [Dmytro Oleksiuk](https://twitter.com/d_olex)

[Blog post](http://blog.cr4.sh/2015/02/exploiting-uefi-boot-script-table.html)  
[Blog post](http://blog.cr4.sh/2015/09/breaking-uefi-security-with-software.html)  
(These blog posts are just going into more details on weaponization of the attacks shown in the original Wojctzuk & Kallenberg paper.)

### “Thunderstrike 2: Sith Strike” by [Trammell Hudson](https://twitter.com/qrs), [Xeno Kovah](https://twitter.com/XenoKovah), and [Corey Kallenberg](https://twitter.com/CoreyKal)

[HITB GSEC 2015 Slides (Updated from BH USA 2015 to add disclosure of additional vulnerability)](https://legbacore.com/Research_files/TS2-HITB_GSEC.pdf)  
[BH USA 2015 Video](https://www.youtube.com/watch?v=CtEdfMP6rJo)  
["Firmworm" demo video](https://www.youtube.com/watch?v=Jsdqom01XzY)

### “The Empire Strikes Back Apple – how your Mac firmware security is completely broken” by [Pedro Vilaça](https://twitter.com/osxreverser)

[Blog post](https://reverse.put.as/2015/05/29/the-empire-strikes-back-apple-how-your-mac-firmware-security-is-completely-broken/)

### “A Bad Dream: Subverting Trusted Platform Module While You Are Sleeping” by [Seunghun Han](https://twitter.com/kkamagui1), Wook Shin, J[Jun-Hyeok Park](https://twitter.com/davepark312), and HyoungChun Kim

[Usenix 2018 Whitepaper](https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-han.pdf)  
[Usenix 2018 Slides](https://www.usenix.org/sites/default/files/conference/protected-files/security18_slides_han.pdf)  
[Usenix 2018 Video](https://www.youtube.com/watch?v=tO870zz2SHg)

### “Finally, I Can Sleep Tonight: Catching Sleep Mode Vulnerabilities of the TPM with Napper” by [Seunghun Han](https://twitter.com/kkamagui1), [Jun-Hyeok Park](https://twitter.com/davepark312), Wook Shin, Junghwan Kang, and HyoungChun Kim

[BH ASIA 2019 Slides](https://i.blackhat.com/asia-19/Thu-March-28/bh-asia-Seunghun-Finally-I-Can-Sleep-Tonight-Catching-Sleep-Mode-Vulnerabilities-of-the-TPM-with-the-Napper.pdf)

### “Bypassing a Hardware-Based Trusted Boot Through x86 CPU Microcode Downgrade” by [Alexander Ermolov](https://twitter.com/flothrone)

[HITB GSEC 2019 Slides](https://gsec.hitb.org/materials/sg2019/D2%20-%20Bypassing%20a%20Hardware-Based%20Trusted%20Boot%20Through%20x86%20CPU%20Microcode%20Downgrade%20-%20Alexander%20Ermolov.pdf)

### “Sleep Attack: Intel Bootguard vulnerability waking from S3” by [Trammell Hudson](https://twitter.com/qrs)

[Blog post](https://trmm.net/Sleep_attack/)
