Using this command : `python chipsec_util.py pci enumerate`

```
[CHIPSEC] Enumerating available PCIe devices...
BDF     | VID:DID   | Vendor                       | Device
-------------------------------------------------------------------------
00:00.0 | 8086:A708 | Intel Corporation            | 
00:02.0 | 8086:A7A1 | Intel Corporation            | Raptor Lake-P [Iris Xe Graphics]
00:04.0 | 8086:A71D | Intel Corporation            | 
00:06.0 | 8086:A74D | Intel Corporation            | 
00:08.0 | 8086:A74F | Intel Corporation            | 
00:14.0 | 8086:51ED | Intel Corporation            | Alder Lake PCH USB 3.2 xHCI Host Controller
00:14.2 | 8086:51EF | Intel Corporation            | Alder Lake PCH Shared SRAM
00:14.3 | 8086:51F1 | Intel Corporation            | 
00:15.0 | 8086:51E8 | Intel Corporation            | Alder Lake PCH Serial IO I2C Controller #0
00:16.0 | 8086:51E0 | Intel Corporation            | Alder Lake PCH HECI Controller
00:1F.0 | 8086:519D | Intel Corporation            | 
00:1F.3 | 8086:51CA | Intel Corporation            | 
00:1F.4 | 8086:51A3 | Intel Corporation            | Alder Lake PCH-P SMBus Host Controller
00:1F.5 | 8086:51A4 | Intel Corporation            | Alder Lake-P PCH SPI Controller
04:00.0 | 15B7:5017 | Sandisk Corp                 | 
```

## View the 256-byte config space

Using this chipsec command : `python chipsec_util.py pci dump 0 0 0`

```
[CHIPSEC] PCI device 00:00.00 configuration:
    _00__01__02__03__04__05__06__07__08__09__0A__0B__0C__0D__0E__0F__
00 | 86  80  08  A7  06  00  90  20  01  00  00  06  00  00  00  00  
10 | 00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  
20 | 00  00  00  00  00  00  00  00  00  00  00  00  AA  17  0C  23  
30 | 00  00  00  00  E0  00  00  00  00  00  00  00  00  00  00  00  
40 | 01  10  DA  FE  00  00  00  00  01  00  DC  FE  00  00  00  00  
50 | C1  02  00  00  F1  A0  00  00  87  00  60  A0  A7  01  00  9A  
60 | 01  00  00  C0  00  00  00  00  01  00  DA  FE  00  00  00  00  
70 | 08  02  00  01  00  04  00  00  00  00  65  00  88  86  40  00  
80 | 30  33  33  33  33  33  33  10  00  00  00  00  00  00  00  00  
90 | 00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  
A0 | 01  00  00  00  04  00  00  00  01  00  80  5F  04  00  00  00  
B0 | 01  00  80  9C  01  00  00  9C  01  00  00  9A  01  00  80  A0  
C0 | 00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  00  
D0 | 1A  02  00  01  00  04  00  00  00  00  00  00  00  00  00  00  
E0 | 09  00  14  01  10  60  00  72  08  00  21  10  01  02  61  66  
F0 | 61  07  1E  00  1D  0F  03  00  00  00  00  00  00  00  00  00 
```

using other things :
```
─$ sudo lspci -s 00:00.0 -xxx
[sudo] password for anis: 
00:00.0 Host bridge: Intel Corporation Raptor Lake-P/U 2p+8e cores Host Bridge/DRAM Controller (rev 01)
00: 86 80 08 a7 06 00 90 20 01 00 00 06 00 00 00 00
10: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
20: 00 00 00 00 00 00 00 00 00 00 00 00 aa 17 0c 23
30: 00 00 00 00 e0 00 00 00 00 00 00 00 00 00 00 00
40: 01 10 da fe 00 00 00 00 01 00 dc fe 00 00 00 00
50: c1 02 00 00 f1 a0 00 00 87 00 60 a0 a7 01 00 9a
60: 01 00 00 c0 00 00 00 00 01 00 da fe 00 00 00 00
70: 08 02 00 01 00 04 00 00 00 00 65 00 88 86 40 00
80: 30 33 33 33 33 33 33 10 00 00 00 00 00 00 00 00
90: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
a0: 01 00 00 00 04 00 00 00 01 00 80 5f 04 00 00 00
b0: 01 00 80 9c 01 00 00 9c 01 00 00 9a 01 00 80 a0
c0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
d0: 1a 02 00 01 00 04 00 00 00 00 00 00 00 00 00 00
e0: 09 00 14 01 10 60 00 72 08 00 21 10 01 02 61 66
f0: 61 07 1e 00 1d 0f 03 00 00 00 00 00 00 00 00 00

```

#lab
