Now lets see how can attacker tries to bypass these protect registers :

![](../../Files/Attachments/Pasted%20image%2020260219050334.png)

When we was looking at the PR0 register it says that it is R/W, so an attacker could rewrite them. However there is a FLOCKDN register that when set to 1 the PRRs registers cant be written to.
### FLOCKDN

![](../../Files/Attachments/Pasted%20image%2020260219054206.png)

this is located at the Hardware sequencing flash status register, and it says that it is R/W/L, L is for lockable.

Lockable means that when this bit is set it is prevented from changing until the system resets.

The registers affected by FLOCKDN in a 5 series chipset :

- PRRs (PR0-4)
  - All of these registers are locked

- Flash Regions Access Permissions Register (FRAP)
  - bits 31:24 (BMWAG) and bits 23:16 (BMRAG), (BIOS Master Read/Write Access granting) which have to do with the BIOS/CPU flash master granting access to its section to other flash masters

- Software Sequencing Flash Control Register (SSFC)*
  - bits 18:16, which configure SPI Cycle Frequency (20 MHz, 33 MHz, or 50 MHz)

- Prefix Opcode Configuration Register (PREOP)
  - Entire register is locked

- Opcode Type Configuration Registers (OPTYPE)*
  - Entire register is locked

- Opcode Menu Configuration Register (OPMENU)*
  - Entire register is locked

in the 100 series chipset :

- PRRs (BIOS_FPR0-4)
  - All of these registers are locked

- Secondary Flash Region Access Permissions (BIOS_SFRACC)
  - bits 31:24 (BMWAG) and bits 23:16 (BMRAG), which have to do with the BIOS/CPU flash master granting access to its section to other flash masters

Note : The GigBit Ethernet card can have its own FLOCKDN

---

We can examine the lockdown bit using Chipsec command `python chipsec_main.py -m common.spi_lock`.

examining my computer :

```
[*] Running module: chipsec.modules.common.spi_lock
[*] Metadata tags: ['OPENSOURCE', 'IA', 'COMMON', 'SPI_LOCK']
[x][ =======================================================================
[x][ Module: SPI Flash Controller Configuration Locks
[x][ =======================================================================
Control: SPIWRITESTATUSDIS
        Description: Write Status Disable
        Register: 8086.SPI.HSFS
        Field: WRSDIS
        Value: 1
        Instance: instance: bus: 0, dev: 31, func: 5, rid: 1, base: 0xA0800000, size: 0x0
[+] SPI write status disable set.
Control: FLASHLOCKDOWN
        Description: Flash Configuration Lock-Down
        Register: 8086.SPI.HSFS
        Field: FLOCKDN
        Value: 1
        Instance: instance: bus: 0, dev: 31, func: 5, rid: 1, base: 0xA0800000, size: 0x0
[+] SPI Flash Controller configuration is locked
[+] PASSED: SPI Flash Controller locked correctly.
```

it is set.

## Limits of PRRs

Other potential things an attacker can exploit after applying the FLOCKDN :

![](../../Files/Attachments/Pasted%20image%2020260219060511.png)

in summary setting up PRR + FLOCKDN is the most important strategy for locking down a system BIOS, without PR's any bypass of SMM global Write protection means an attacker is automatically able to modify the BIOS

PRR enforcement :
- Overrides the Flash Master permissions
- Prevents Reads/Writes directly from the flash, even when the processor is running in SMM

Usage of PRRs force the BIOS makes to perform BIOS updates after reset (once the PRRs become unlocked), only the vendor can reliably determine whether it is safe to not cover everything with PRRs

BIOSes (UEFI BIOSes in particular) will tend to have NVRAM that may be expected to be runtime-writable, which there for cant be covered by PRRs

Newer BIOSes will tend to get larger over time changing the correct ranges.
