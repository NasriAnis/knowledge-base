https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1/block-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@sequential+block@443eac63900445c3a7e5ae0183850918/block-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@vertical+block@0177acc4547140eb9fbcdfdc00d6a72f

## Variable ports

```
─$ lspci | grep -i "isa\|lpc"
00:1f.0 ISA bridge: Intel Corporation Raptor Lake LPC/eSPI Controller (rev 01)

─$ sudo lspci -s 00:1f.0 -xxx
[sudo] password for anis: 
00:1f.0 ISA bridge: Intel Corporation Raptor Lake LPC/eSPI Controller (rev 01)
00: 86 80 9d 51 07 04 00 00 01 00 01 06 00 00 80 00
10: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
20: 00 00 00 00 00 00 00 00 00 00 00 00 aa 17 0c 23
30: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
40: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
50: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
60: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
70: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
80: 10 00 03 3c 01 16 7c 00 e1 15 0c 00 81 06 0c 00
90: 81 00 0c 00 10 2f 00 00 00 00 00 00 00 00 00 00
a0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
b0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
c0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
d0: 00 00 00 00 00 00 00 00 cf ff 00 00 a6 00 00 00
e0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
f0: 00 00 00 00 00 00 00 00 b5 0f 11 01 00 00 00 00
```

We see in the first command that the LPC is placed in the Bus 00 Device 1f function 0, the second command allows you to look past the human-readable labels and see the raw configuration data where variables like **PMBASE** and **TCOBASE** are actually defined.

You can find the ACPI range by searching for the "Power Management" label in your I/O map:
```
sudo cat /proc/ioports | grep -i "ACPI"
```

output :
```
─$ sudo cat /proc/ioports | grep -i "ACPI"                               
  1800-1803 : ACPI PM1a_EVT_BLK
  1804-1805 : ACPI PM1a_CNT_BLK
  1808-180b : ACPI PM_TMR
  1850-1850 : ACPI PM2_CNT_BLK
  1860-187f : ACPI GPE0_BLK
```

On your Raptor Lake system, the **PMBASE** is set to `0x1800`. I will install chipsec and search for the TCOBASE :

```
--------------------------------------------------------------------------------
 I/O Range                           | B:D.F   | Base             | Size     | En? | Description
--------------------------------------------------------------------------------
 ABASE                               | fixed   | 0000000000001800 | 00000100 | 1   | ACPI Base Address
 PMBASE                              | fixed   | 0000000000001800 | 00000100 | 1   | ACPI Base Address
 SMBUS_BASE                          | 00:1F.4 | 000000000000EFA0 | 00000020 | 1   | SMBus Base Address
 TCOBASE                             | 00:1F.4 | 0000000000000400 | 00000020 | 1   | TCO Base Address
```

https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1/block-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@sequential+block@40146d2467344c3a89bf16e481f8a087/block-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@vertical+block@7174de7a4f064b849166854a4cda0a8f

#lab
