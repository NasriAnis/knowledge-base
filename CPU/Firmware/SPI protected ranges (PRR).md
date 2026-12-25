How to stop some one from infecting (writing) to the BIOS ? 

This is the job of the vendor, we will introduce threat trees this give what the vendor and an attacker can do. 

![](../../Files/Attachments/Pasted%20image%2020260219042113.png)
## Flash protection mechanism

Intel has 2 main protection mechanism :
![](../../Files/Attachments/Pasted%20image%2020260219042405.png)

we will cover the BIOS range write protection now and the write protect after [BIOS lock enable (BLE)](BIOS%20lock%20enable%20%28BLE%29.md).

Reset override means that when the system is reset the protection goes away.

BIOS range write protection is the most important line of defense, there are 5 protected range registers (0-4) with independent R/W permissions.

Setting up these prevents reads and or writes in the flash until the system is reset.
#### Protected range registers PRRs
the PRRs are enforced when someones using the SPI flash MMIO registers to read or write to the BIOS but doesn't apply to direct memory access (but there is no write capabilities via direct memory access).

Protected ranges apply to either descriptor mode or non descriptor mode, when set and locked even the SMM has is not capable to bypass them.

![](../../Files/Attachments/Pasted%20image%2020260219043607.png)

The protected range base, so the 13 bit are used as the most significant 13 bit of a flash write linear address where the protection should start the last bits are assumed to be 0 (the protection starts at some 0x1000 alignment)

for the protected range limit there the last bits are assumed to be 1s (FFF)

For a 100 chipset data sheet :

![](../../Files/Attachments/Pasted%20image%2020260219044315.png)

it looks different we don't have something in the SPIBAR MMIO range instead the protected range registers are found in device 31 function 5 (SPI device that had a pointer in the SPI BAR 0 to a SPIBAR area where the flash read and write registers where)

---

Using Chipsec we can read the PRRs `python chipsec_main.py -m common.bios_wp`.

my computer examination :

```
[*] Running module: chipsec.modules.common.bios_wp
[*] Metadata tags: ['OPENSOURCE', 'IA', 'COMMON', 'BIOS_WP']
[x][ =======================================================================
[x][ Module: BIOS Region Write Protection
[x][ =======================================================================
Control: BIOSLOCKENABLE
        Description: BIOS Lock Enable
        Register: 8086.SPI.BC
        Field: BLE
        Value: 1
        Instance: bus: 0, dev: 31, func: 5, rid: 1
[+] BIOS region write protection is enabled (writes restricted to SMM)

[*] BIOS Region: Base = 0x02700000, Limit = 0x03FFFFFF
SPI Protected Ranges
------------------------------------------------------------
PRx (offset) | Value    | Base     | Limit    | WP? | RP?
------------------------------------------------------------
PR0 (84)     | BFFF319E | 0319E000 | 03FFFFFF | 1   | 0 
PR1 (88)     | AFFF2880 | 02880000 | 02FFFFFF | 1   | 0 
PR2 (8C)     | 00000000 | 00000000 | 00000000 | 0   | 0 
PR3 (90)     | 00000000 | 00000000 | 00000000 | 0   | 0 
PR4 (94)     | 00000000 | 00000000 | 00000000 | 0   | 0 

[*] Checking instance: bus: 0, dev: 31, func: 5, rid: 1
[*] BIOS Region: Base = 0x02700000, Limit = 0x03FFFFFF

```
