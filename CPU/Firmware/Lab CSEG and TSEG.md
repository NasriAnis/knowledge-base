## CSEG

This lab is theoretically only applicable to CPUs <= 9th generation, since the 10th and 11th gen datasheets don’t list SMRAMC…but if you have >= 10th gen, try the Chipsec easy mode, and LMK in the forums what the output is. (I’m curious if it’s still just in the same place, just undocumented.)

### RWEverything

1. Find the SMRAMC register in your datasheet. Read it via a PCI window.
2. Confirm G_SMRAME == 1, D_OPEN == 0, and D_LCK == 1.

### Chipsec

#### Hard-Mode

1. Find the SMRAMC register in your datasheet. Read it via PCI commands.
2. Confirm G_SMRAME == 1, D_OPEN == 0, and D_LCK == 1.

#### Easy-Mode:

1. Run “_python chipsec_main.py -m common.smm_”, and confirm G_SMRAME == 1, D_OPEN == 0, and D_LCK == 1.

[Chipsec documentation about the common.smm module.](https://chipsec.github.io/modules/chipsec.modules.common.smm.html)

## TSEG

### RWEverything

1. Find the TSEG register in your datasheet. Read it via a memory window. Write down the base.
2. Find the “Based of GTT Stolen Memory” (BGSM) register in your datasheet. The base of this register - 1 is the limit of the TSEG region.

### Chipsec

#### Hard-mode:

1. Find the TSEG register in your datasheet. Read it via PCI config space data read. Write down the base.
2. Find the “Based of GTT Stolen Memory” (BGSM) register in your datasheet. Read it via PCI config space data read. The base of this register - 1 is the limit of the TSEG region.

#### Easy-mode:

1. Issue “_python chipsec_main.py -m common.smm_dma_”, and look at the range it specifies.

[Chipsec documentation about the common.smm_dma module.](https://chipsec.github.io/modules/chipsec.modules.common.smm_dma.html)

---
After searching in the documentation of my device CPU :

![](../../Files/Attachments/Pasted%20image%2020260224061707.png)

i found the location of TSEG, now lets view it using chipsec.

using this command : `python chipsec_util.py pci read 0 0 0 0xB8 4`
- `0 0 0` = Bus 0, Device 0, Function 0
- `0xB8` = offset
- `4` = 4 bytes (32-bit)

we get this output :
```
[CHIPSEC] PCI 00:00.00 + 0xB8: 0x9A000001
```

after parsing it and taking the bits 31:20 :
`9A0`

lets see using this command if we are right `python chipsec_main.py -m common.smm_dma`: 

```
[*] Running module: chipsec.modules.common.smm_dma
[*] Metadata tags: ['OPENSOURCE', 'IA', 'COMMON', 'SMM_DMA']
[x][ =======================================================================
[x][ Module: SMM TSEG Range Configuration Check
[x][ =======================================================================
[*] TSEG      : 0x0000000000000000 - 0x-000000000000001 (size = 0x00000000)
[*] SMRR range: 0x000000009A000000 - 0x000000009BFFFFFF (size = 0x02000000)

[*] Checking TSEG range configuration..
[-] TSEG range doesn't cover entire SMRAM
[-] FAILED: TSEG is not properly configured. Portions of SMRAM may be vulnerable to DMA attacks

[CHIPSEC] ***************************  SUMMARY  ***************************
[CHIPSEC] Time elapsed            0.013
[CHIPSEC] Modules failed to run   0:
[CHIPSEC] Modules passed          0:
[CHIPSEC] Modules information     0:
[CHIPSEC] Modules failed          1:
[-] FAILED: chipsec.modules.common.smm_dma
[CHIPSEC] Modules with warnings   0:
[CHIPSEC] Modules not applicable  0:
[CHIPSEC] Modules total           1
[CHIPSEC] *****************************************************************
```

we can see that ... but Notice the contradiction earlier the manual read gave:

```
PCI 00:00.00 + 0xB8: 0x9A000001  →  TSEG base = 0x9A000000, LOCKED
```

But CHIPSEC's `smm_dma` module is reading TSEG base as `0x00000000`. This means CHIPSEC doesn't know where to read TSEGMB for your RPL-U platform and is falling back to zero.

Meanwhile the SMRR is correct at `0x9A000000–0x9BFFFFFF` (32MB) this is the CPU's own MSR-based protection and it matches your manual read perfectly.

#lab
