# Look Up PCIEXBAR

1. Find the definition of PCIEXBAR in your data sheet that contains your DRAM Controller PCIe device configuration address space description.
2. Read the value of PCIEXBAR out of configuration address space with either RWE or Chipsec.
3. **Write down only the memory address where PCIEXBAR starts, into your Arch4001-cheat-sheet.txt.**

# Access Compatible PCI Configuration Address Space via MMIO

1. Using the “MMIO Encoding” calculation from the slides, in conjunction with the known PCIEXBAR value, calculate the offset to the LPC Device (BDFO 0:31:0) configuration address space.
2. Use a physical memory address read (in RWE and/or Chipsec) to read the 2 bytes of data corresponding to the LPC Device ID.
3. Confirm it matches your expected LPC Device ID.

**_Note:_** Because _there may be a bug in Chipsec’s reading of physical memory **on Linux** right now_, you can sanity check your methodology by reading e.g. 0x100 bytes from BDF 0:0:0 via MMIO. You can then compare that to what you see when accessing via the pci dump command. If it’s not the same for BDF 0:0:0, then you wouldn’t expect it to be correct for the LPC device either.

# Access PCIe Extended Configuration Address Space via MMIO

1. This exercise starts with a little RTFM: Look in your CPU and PCH datasheets for a _PCI configuration address space register layout summary table_ (usually at the beginning of the section), which indicates it has registers at or beyond offset 0x100.
    -  _Hint:_ Maybe PCI express controllers or high definition audio depending on your hardware?…
2. Once you’ve identified a BDFO of an address beyond the compatible configuration address space (i.e. offset >= 0x100), calculate the offset from the PCIEXBAR, and read that offset via MMIO.
---
# Look Up PCIEXBAR

I will first look at 0:0.0 then at offset 0x60 :
```
 ╰─$ sudo lspci -s 00:00.0 -xxx 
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

Decoding the PCIEXBAR: Reading this as a little-endian 64-bit value:
- Raw bytes: `01 00 00 c0 00 00 00 00`
- As 64-bit value: `0x00000000c0000001`

**Breaking it down:**
- **Bit 0** = `1` → PCIEXBAR is **ENABLED**
- **Bits [2:1]** = `00` → **256 MB** address space (256 buses)
- **Bits [63:28]** = `0xC0000000` → **Base Address**

PCIe MMCONFIG Base Address: **Base Address: 0xC0000000** (3 GB)

This means PCIe configuration space is mapped from:
- **Start**: `0xC0000000`
- **End**: `0xCFFFFFFF` (256 MB range)

We can verify that by doing :
```
 ╰─$ sudo cat /proc/iomem | grep -E "c0000000|PCI"
  000a0000-000bffff : PCI Bus 0000:00
a0800000-bfffffff : PCI Bus 0000:00
  a2000000-ae1fffff : PCI Bus 0000:50
  b0000000-bc1fffff : PCI Bus 0000:20
  bc200000-bc2fffff : PCI Bus 0000:04
c0000000-cfffffff : PCI ECAM 0000 [bus 00-ff]
4000000000-7fffffffff : PCI Bus 0000:00
  6000000000-601bffffff : PCI Bus 0000:20
  6020000000-603bffffff : PCI Bus 0000:50
```

Perfect! There it is:
```
c0000000-cfffffff : PCI ECAM 0000 [bus 00-ff]
```

- **Start**: `0xC0000000` (3 GB)
- **End**: `0xCFFFFFFF` (3.25 GB)
- **Size**: 256 MB
- **Bus Range**: 00-FF (256 buses, 0-255)
# Access Compatible PCI Configuration Address Space via MMIO

Each PCIe device's configuration space is accessed at:
```
Physical Address = 0xC0000000 + (Bus × 1MB) + (Device × 32KB) + (Function × 4KB) + Register_Offset
```

Or in bit terms:
```
Address = 0xC0000000 | (Bus << 20) | (Device << 15) | (Function << 12) | Offset
```

The USB interface is at D20:F0, so its address is 0xC0000000 + (0x14 << 15) = 0xC00A0000. The calculation below is for the LPC device 0:31:0 :

![](../../Files/Attachments/Pasted%20image%2020260213062013.png)

Calculation :
```
Base Address:  0xC0000000
Bus 0:         + (0 << 20)    = 0x00000000
Device 0x1F:   + (0x1F << 15) = 0x003E0000  (31 × 32768)
Function 0:    + (0 << 12)    = 0x00000000
Offset:        + 0x00         = 0x00000000
────────────────────────────────────────────
Final Address: 0xC03E0000
```
# Access PCIe Extended Configuration Address Space via MMIO

![](../../Files/Attachments/Pasted%20image%2020260213063756.png)

```
PCIEXBAR = 0xC0000000
Bus = 0
Device = 0x1F (31)
Function = 0
Offset = 0x200

Address = 0xC0000000 + (0 << 20) + (0x1F << 15) + (0 << 12) + 0x200
Address = 0xC0000000 + 0x003E0000 + 0x0000 + 0x200
Address = 0xC03E0200
```

#lab
