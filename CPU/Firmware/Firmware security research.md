## Copernicus 2

Copernicus 2: SENTER the Dragon! by [Xeno Kovah](https://twitter.com/xenokovah), [John Butterworth](https://twitter.com/jwbutterworth3), [Corey Kallenberg](https://twitter.com/CoreyKal), and [Sam Cornwell](https://twitter.com/ssc0rnwell)

[CSW 2013 Slides](https://www.mitre.org/sites/default/files/publications/Copernicus2-SENTER-the-Dragon-CSW-.pdf)  
- This research describes how a hardware mechanism we haven’t covered can allow a SMM-resident attacker to MitM SPI flash reads/writes. Thus, they can hide from SPI-dumping tools. It also proposes a countermeasure by using Intel Trusted Execution Technology (TXT) to provide a safe space from which to measure the flash chip.

## Option ROM attacks

### “Implementing and Detecting a PCI Rootkit” by John Heasman

[BH DC 2007 Whitepaper](https://www.blackhat.com/presentations/bh-dc-07/Heasman/Paper/bh-dc-07-Heasman-WP.pdf)

### “De Mysteriis Dom Jobsivs: Mac EFI Rootkits” by [Snare](https://twitter.com/snare)

[BH USA 2012 Slides](http://ho.ax/downloads/De_Mysteriis_Dom_Jobsivs_Black_Hat_Slides.pdf)  
[BH USA 2012 Whitepaper](http://ho.ax/downloads/De_Mysteriis_Dom_Jobsivs_Black_Hat_Paper.pdf)  
[BH USA 2012 Video](https://www.youtube.com/watch?v=W21ZIaKf5HA)

### “UEFI and PCI Bootkits” by [Pierre Chifflier](https://twitter.com/pollux7)

[PacSec 2012 Slides](https://web.archive.org/web/20160513014703/https://pacsec.jp/psj13/psj2013-day2_Pierre_pacsec-uefi-pci.pdf)

### “Thundergate” by Saul St. John

[2013 School Research Project Whitepaper](https://web.archive.org/web/20160319092435/http://thundergate.io/tg_old.pdf)  
[Code](https://github.com/sstjohn/thundergate)  
(Despite never being presented at a conference, Thundergate is especially important because he provided a public tool by which to upload a custom OROM to an Apple Thunderbolt Ethernet adapter for experimenting with attacks on Thunderbolt-equipped systems.)

### “Thunderstrike: EFI bootkits for Apple MacBooks” by [Trammell Hudson](https://twitter.com/qrs)

[Website](https://trmm.net/Thunderstrike_31c3)  
[CCC 2014 (31C3) Video](https://www.youtube.com/watch?v=TsRt76v8gPQ)

### “Thunderstrike 2: Sith Strike” by [Trammell Hudson](https://twitter.com/qrs), [Xeno Kovah](https://twitter.com/XenoKovah), and [Corey Kallenberg](https://twitter.com/CoreyKal)

[HITB GSEC 2015 Slides (Updated from BH USA 2015 to add disclosure of additional vulnerability)](https://legbacore.com/Research_files/TS2-HITB_GSEC.pdf)  
[BH USA 2015 Video](https://www.youtube.com/watch?v=CtEdfMP6rJo)  
["Firmworm" demo video](https://www.youtube.com/watch?v=Jsdqom01XzY)

### SonicScrewdriver by The CIA!

[Wiki-Leaked CIA documentation of a weaponized Apple Thunderbolt Ethernet adapter OROM-based attack](https://wikileaks.org/vault7/document/SonicScrewdriver_1p0/)  
Note: This is leaked classified information. US citizens with a security clearance are _technically_ not allowed to read this (according to the brainless automata who enforce those sort of rules). You should _definitely_ just let your adversaries read it, but you should _definitely_ not read it yourselves. :P

## SMI suppression and flash protection

### SMI Suppression

#### Setup for Failure by [Corey Kallenberg](https://twitter.com/CoreyKal), [Sam Cornwell](https://twitter.com/ssc0rnwell), [Xeno Kovah](https://twitter.com/xenokovah), [John Butterworth](https://twitter.com/jwbutterworth3)

[CSW 2014 Slides](https://hackinparis.com/data/slides/2014/JohnButterworth.pdf) (Start on slide 63).

#### Summary of Attacks Against BIOS and Secure Boot by [Yuriy Bulygin](https://twitter.com/c7zero), [John Loucaides](https://twitter.com/JohnLoucaides), [Andrew Furtak](https://twitter.com/a_furtak), [Oleksandr (Alex) Bazhaniuk](https://twitter.com/abazhaniuk), [Alexander Matrosov](https://twitter.com/matrosov)

[Defcon 2015 Slides](https://www.c7zero.info/stuff/DEFCON22-BIOSAttacks.pdf)  
[Defcon 2015 Video](https://www.youtube.com/watch?v=QDSlWa9xQuA)

#### SENTER Sandman: Using Intel TXT to Attack BIOSes by [Xeno Kovah](https://twitter.com/xenokovah), [Corey Kallenberg](https://twitter.com/CoreyKal), [John Butterworth](https://twitter.com/jwbutterworth3), [Sam Cornwell](https://twitter.com/ssc0rnwell)

[HITB KUL 2014 Slides](https://conference.hitb.org/hitbsecconf2014kul/materials/D1T1%20-%20SENTER%20Sandman%20-%20Using%20Intel%20TXT%20to%20Attack%20BIOSes.pdf)  
[HITB KUL 2014 Whitepaper](https://conference.hitb.org/hitbsecconf2014kul/wp-content/uploads/2014/08/HITB2014KUL-SENTER-Sandman.pdf)  
[HITB KUL 2014 Video](https://vimeo.com/117156508)

---

### Hardware Race Condition

#### “Attacks on UEFI security, inspired by Darth Venamis’s misery and Speed Racer” by Rafal Wojctzuk and [Corey Kallenberg](https://twitter.com/CoreyKal)

Specifically the SpeedRacer portion. You won’t learn about the Darth Venamis portion until the sleep/wake attacks portion of this class.

[Speed Racer whitepaper](https://bromiumlabs.files.wordpress.com/2015/01/speed_racer_whitepaper.pdf)  
[CCC 2014 (31C3) Slides](https://bromiumlabs.files.wordpress.com/2015/01/attacksonuefi_slides.pdf)  
[CCC 2014 (31C3) Video](https://www.youtube.com/watch?v=k7MEYMFN54o)

---

### Exploiting A Memory Corruption Vulnerability in the BIOS Before Flash Is Locked

(This is not all such attacks, just a quick sampling. For all attacks, see [The Timeline](https://darkmentor.com/timeline.html).)

#### Attacking Intel BIOS by Rafal Wojctzuk and [Alexander Tereshkin](https://twitter.com/alextereshkin)

[BH 2009 Slides](https://invisiblethingslab.com/resources/bh09usa/Attacking%20Intel%20BIOS.pdf)

#### Defeating Signed BIOS Enforcement by [Corey Kallenberg](https://twitter.com/CoreyKal), [John Butterworth](https://twitter.com/jwbutterworth3), [Sam Cornwell](https://twitter.com/ssc0rnwell), [Xeno Kovah](https://twitter.com/xenokovah)

[HITB KUL 2013 Slides](http://conference.hitb.org/hitbsecconf2013kul/materials/D1T1%20-%20Kallenberg,%20Kovah,%20Butterworth%20-%20Defeating%20Signed%20BIOS%20Enforcement.pdf)  
[HITB KUL 2013 Whitepaper](http://www.mitre.org/sites/default/files/publications/defeating-signed-bios-enforcement.pdf)

#### Extreme Privilege Escalation on Windows 8/UEFI Systems by [Corey Kallenberg](https://twitter.com/CoreyKal), [Xeno Kovah](https://twitter.com/xenokovah), [John Butterworth](https://twitter.com/jwbutterworth3), [Sam Cornwell](https://twitter.com/ssc0rnwell)

[BH 2014 Slides](https://www.mitre.org/sites/default/files/publications/14-2221-extreme-escalation-presentation.pdf)  
[BH 2014 Whitepaper](https://www.mitre.org/sites/default/files/publications/14-2221-extreme-escalation.pdf)  
[BH 2014 Video](https://www.youtube.com/watch?v=X_Jxsl3vVcA)

#### Safeguarding UEFI Ecosystem: Firmware Supply Chain is Hard(coded) by [Alexander Tereshkin](https://twitter.com/alextereshkin), [Alex Matrosov](https://twitter.com/matrosov), [Adam ‘pi3’ Zabrocki](https://twitter.com/Adam_pi3)

[BH 2021 Slides](https://i.blackhat.com/USA21/Wednesday-Handouts/us-21-Safeguarding-UEFI-Ecosystem-Firmware-Supply-Chain-Is-Hardcoded.pdf)

---

https://www.nccgroup.com/research-blog/stepping-insyde-system-management-mode/

https://jjensn.com/at-home-in-your-firmware/

https://www.sentinelone.com/labs/zen-and-the-art-of-smm-bug-hunting-finding-mitigating-and-detecting-uefi-vulnerabilities/
