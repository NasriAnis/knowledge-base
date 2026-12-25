# RWEverything

1. Use the MSRs window and enter “IA32_SMRR_PHYSBASE” and “IA32_SMRR_PHYSMASK” in the form “MSR_NAME=HexMSRNumber”. (Alternatively they can be read from the RWE command line interface with “rdmsr HexMSRNumber").

[![](https://p.ost2.fyi/asset-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@asset+block@1_RWE_Reading_MSRs.png)](https://p.ost2.fyi/asset-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@asset+block@1_RWE_Reading_MSRs.png)

[![](https://p.ost2.fyi/asset-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@asset+block@2_RWE_Reading_SMRRs_Specifically.png)](https://p.ost2.fyi/asset-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@asset+block@2_RWE_Reading_SMRRs_Specifically.png)

2. Interpret the values according to the SDM.
3. Does the range cover the entire TSEG range?

# Chipsec

## Hard-mode:

1. Read IA32_SMRR_PHYSBASE and IA32_SMRR_PHYSMASK via the chipsec_util.py MSR command ("_python chipsec_util.py msr -h_")
2. Interpret the values according to the SDM.
3. Does the range cover the entire TSEG range?

## Easy-mode:

1. Issue “_python chipsec_main.py -m common.smm_dma_”, and look at the range it specifies.

[Chipsec documentation about the common.smm_dma module.](https://chipsec.github.io/modules/chipsec.modules.common.smm_dma.html)

---

First lets search in the Intel SDM manual [Intel SDM Vol 3](../../Files/PDFs/325384-090-sdm-vol-3abcd.pdf):

![](../../Files/Attachments/Pasted%20image%2020260225064130.png)

searching for the SMRRs.

using the appropriate Chipsec commands and the value in the manual :

```
[CHIPSEC] Executing command 'msr' with args ['0x1F2']

[CHIPSEC] CPU0: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU1: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU2: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU3: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU4: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU5: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU6: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU7: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU8: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU9: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU10: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)
[CHIPSEC] CPU11: RDMSR( 0x1f2 ) = 000000009A000006 (EAX=9A000006, EDX=00000000)


[CHIPSEC] Executing command 'msr' with args ['0x1F3']

[CHIPSEC] CPU0: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU1: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU2: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU3: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU4: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU5: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU6: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU7: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU8: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU9: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU10: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
[CHIPSEC] CPU11: RDMSR( 0x1f3 ) = 00000000FE000C00 (EAX=FE000C00, EDX=00000000)
```

Interpreting the value : 

![](../../Files/Attachments/Pasted%20image%2020260225064741.png)

phybase : 
- type = `0x6` Write back :
![](../../Files/Attachments/Pasted%20image%2020260225065552.png)

- base = `0x9A000` that means : `0x9A000000`

Phymask
- valid = `0x1`
- mask = `0xFE000` that means Mask = `0xFE000000`

Now lets see if it covers TSEG [TSEG SMRAM](TSEG%20SMRAM.md) : `[CHIPSEC] PCI 00:00.00 + 0xB8: 0x9A000001`
And BGSM [TSEG SMRAM](TSEG%20SMRAM.md) : `[CHIPSEC] PCI 00:00.00 + 0xB4: 0x9C000001`

they are in the range.

#lab
