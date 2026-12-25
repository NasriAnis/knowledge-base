1. Run `python chipsec_main.py -m common.bios_wp`, and check if both BLE and SMM_BWP are set.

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

[!] SPI protected ranges write-protect parts of BIOS region (other parts of BIOS can be modified)

[+] PASSED: BIOS is write protected
```

2. Run `python chipsec_main.py -m common.bios_smi` and check if both “Global SMI enable” and “TCO SMI enable” are equal to 1, and if both “TCO SMI Lock” and “SMI Lock” are reported as locked.

```
[*] Running module: chipsec.modules.common.bios_smi
[*] Metadata tags: ['OPENSOURCE', 'IA', 'COMMON', 'BIOS_SMI']
[x][ =======================================================================
[x][ Module: SMI Events Configuration
[x][ =======================================================================
[+] SMM BIOS region write protection is enabled (SMM_BWP is used)

[*] Checking SMI enables..
WARNING: Attempted to get field BA from null register 8086.PMC.ABASE
Control: TCOSMIENABLE
        Description: TCO SMI Enable
        Register: 8086.PMC.SMI_EN
        Field: TCO_EN
        Value: 1
        Instance: instance: bus: None, dev: None, func: None, rid: 255, base: None, size: 0x0
Control: GLOBALSMIENABLE
        Description: Global SMI Enable
        Register: 8086.PMC.SMI_EN
        Field: GBL_SMI_EN
        Value: 1
        Instance: instance: bus: None, dev: None, func: None, rid: 255, base: None, size: 0x0
[+] All required SMI events are enabled

[*] Checking SMI configuration locks..
Control: TCOSMILOCK
        Description: TCO SMI Lock
        Register: 8086.SMBUS.TCO1_CNT
        Field: TCO_LOCK
        Value: 1
        Instance: bus: 0, dev: 31, func: 4, rid: 1
[+] TCO SMI configuration is locked (TCO SMI Lock)
[+] SMI events global configuration is locked (SMI Lock)

[+] PASSED: All required SMI sources seem to be enabled and locked
```

#lab
