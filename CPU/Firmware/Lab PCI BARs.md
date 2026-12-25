In linux to view the PCI devices and output the configs :
```
# List all PCI devices
lspci

# Verbose output with more details
lspci -v

# Even more verbose
lspci -vv

# Show hex dump of config space (first 64 bytes - standard header)
lspci -x

# Show full hex dump (256 bytes for PCIe, includes extended config)
lspci -xxx

# Specific device by bus address
lspci -s 00:1f.3 -xxx
```

for me :
```
() ~  
 ╰─$ lspci                
00:00.0 Host bridge: Intel Corporation Raptor Lake-P/U 2p+8e cores Host Bridge/DRAM Controller (rev 01)
00:02.0 VGA compatible controller: Intel Corporation Raptor Lake-P [Iris Xe Graphics] (rev 04)
00:04.0 Signal processing controller: Intel Corporation Raptor Lake Dynamic Platform and Thermal Framework Processor Participant (rev 01)
00:06.0 PCI bridge: Intel Corporation Raptor Lake PCIe 4.0 Graphics Port (rev 01)
00:07.0 PCI bridge: Intel Corporation Raptor Lake-P Thunderbolt 4 PCI Express Root Port #0 (rev 01)
00:07.2 PCI bridge: Intel Corporation Raptor Lake-P Thunderbolt 4 PCI Express Root Port #2 (rev 01)
00:08.0 System peripheral: Intel Corporation GNA Scoring Accelerator module (rev 01)
00:0d.0 USB controller: Intel Corporation Raptor Lake-P Thunderbolt 4 USB Controller (rev 01)
00:0d.2 USB controller: Intel Corporation Raptor Lake-P Thunderbolt 4 NHI #0 (rev 01)
00:0d.3 USB controller: Intel Corporation Raptor Lake-P Thunderbolt 4 NHI #1 (rev 01)
00:14.0 USB controller: Intel Corporation Alder Lake PCH USB 3.2 xHCI Host Controller (rev 01)
00:14.2 RAM memory: Intel Corporation Alder Lake PCH Shared SRAM (rev 01)
00:14.3 Network controller: Intel Corporation Raptor Lake PCH CNVi WiFi (rev 01)
00:15.0 Serial bus controller: Intel Corporation Alder Lake PCH Serial IO I2C Controller #0 (rev 01)
00:16.0 Communication controller: Intel Corporation Alder Lake PCH HECI Controller (rev 01)
00:1f.0 ISA bridge: Intel Corporation Raptor Lake LPC/eSPI Controller (rev 01)
00:1f.3 Audio device: Intel Corporation Raptor Lake-P/U/H cAVS (rev 01)
00:1f.4 SMBus: Intel Corporation Alder Lake PCH-P SMBus Host Controller (rev 01)
00:1f.5 Serial bus controller: Intel Corporation Alder Lake-P PCH SPI Controller (rev 01)
04:00.0 Non-Volatile memory controller: Sandisk Corp WD Black SN770 / PC SN740 256GB / PC SN560 (DRAM-less) NVMe SSD (rev 01)

() ~  
 ╰─$ lspci -s 00:14.3 -xxx
00:14.3 Network controller: Intel Corporation Raptor Lake PCH CNVi WiFi (rev 01)
00: 86 80 f1 51 06 04 10 00 01 00 80 02 00 00 80 00
10: 04 40 1c 3d 60 00 00 00 00 00 00 00 00 00 00 00
20: 00 00 00 00 00 00 00 00 00 00 00 00 86 80 90 00
30: 00 00 00 00 c8 00 00 00 00 00 00 00 ff 01 00 00
```

## Key Fields Decoded

Header (0x00-0x0F) :
- **0x00-0x01**: Vendor ID = `0x8086` (Intel)
- **0x02-0x03**: Device ID = `0x51f1` (Raptor Lake WiFi)
- **0x04-0x05**: Command = `0x0406`
    - Bus Master enabled
    - Memory Space enabled
- **0x06-0x07**: Status = `0x0010`
- **0x08**: Revision = `0x01`
- **0x09-0x0B**: Class Code = `0x028000` (Network Controller)
- **0x0E**: Header Type = `0x80` (Multi-function device)

BARs (0x10-0x27) :

BAR0 (0x10-0x13): `0x3d1c4004`
- Value in little-endian: `04 40 1c 3d`
- This is a **64-bit memory BAR** (bit 0 = 0, bits 2-1 = 10)
- Prefetchable: bit 3 = 0 (not prefetchable)
- Base Address: `0x3d1c4000` (after masking lower bits)

BAR1 (0x14-0x17): `0x00000060`
- Upper 32 bits of the 64-bit BAR0 address
- Full 64-bit address: `0x00000060_3d1c4000`

BAR2-5: All zeros (unused)

### Other Important Fields
- **0x2C-0x2F**: Subsystem Vendor/Device = `0x8086 0x0090`
- **0x34**: Capabilities Pointer = `0xC8` (offset where capability list starts)
- **0x3C**: Interrupt Line = `0xFF` (not assigned/not used)
- **0x3D**: Interrupt Pin = `0x01` (INTA#)

---
## For the exercise

```
# Current BAR0 value
BAR0 = 0x3d1c4004

# To do the exercise:

# 1. Save original
ORIGINAL=0x3d1c4004

# 2. Write all Fs to BAR0 (offset 0x10)
sudo setpci -s 00:14.3 0x10.l=0xffffffff

# 3. Read back to calculate size
sudo setpci -s 00:14.3 0x10.l
# You'll get something like 0xffffe004

# Calculate size:
# Mask: 0xffffe000 (clear lower bits)
# Invert: ~0xffffe000 = 0x00001fff
# Add 1: 0x00002000 = 8192 bytes (8KB)

# 4. Restore (WiFi will be broken until reboot anyway)
sudo setpci -s 00:14.3 0x10.l=0x3d1c4004

# 5. Reboot to fix WiFi
sudo reboot
```

---
### Using chipsec
### Step 1: View Current Config Space
```bash
# Dump the entire config space for device 00:14.3
# Format: chipsec_util pci dump <bus> <device> <function>
sudo chipsec_util pci dump 0 14 3
```

**Expected output:**
```
[*] PCI device 00:14.3 configuration:
0x00: 86 80 f1 51 06 04 10 00 01 00 80 02 00 00 80 00
0x10: 04 40 1c 3d 60 00 00 00 00 00 00 00 00 00 00 00
0x20: 00 00 00 00 00 00 00 00 00 00 00 00 86 80 90 00
0x30: 00 00 00 00 c8 00 00 00 00 00 00 00 ff 01 00 00
...
```
### Step 2: Read and Save BAR0 Value
```bash
# Read BAR0 (offset 0x10, 4 bytes)
# Format: chipsec_util pci read <bus> <device> <function> <offset> <width>
sudo chipsec_util pci read 0 14 3 0x10 4
```

**Expected output:**
```
[*] Reading PCI configuration register 0x10 at B:D.F 00:14.3
[*] PCI 00:14.3 +0x10: 0x3D1C4004
```

**💾 SAVE THIS VALUE: `0x3D1C4004`**
### Step 3: Write 0xFFFFFFFF to BAR0
```bash
# Write all Fs to BAR0
# Format: chipsec_util pci write <bus> <device> <function> <offset> <value> <width>
sudo chipsec_util pci write 0 14 3 0x10 0xFFFFFFFF 4
```

**Expected output:**
```
[*] Writing 0xFFFFFFFF to PCI configuration register 0x10 at B:D.F 00:14.3
```

**Your WiFi is now broken!**
### Step 4: Read Back and Calculate Size
```bash
# Read the value back
sudo chipsec_util pci read 0 14 3 0x10 4
```

**Expected output:**
```
[*] PCI 00:14.3 +0x10: 0xFFFFE004
```
### Calculate BAR Size:
```python
# In Python or manually:

readback = 0xFFFFE004

# This is a 64-bit memory BAR (bits 0-2: 100 = 0x4)
# Mask off lower 4 bits for memory BAR
masked = readback & 0xFFFFFFF0  # = 0xFFFFE000

# Invert to get size mask
inverted = ~masked & 0xFFFFFFFF  # = 0x00001FFF

# Add 1 to get size
size = inverted + 1  # = 0x2000 = 8192 bytes = 8 KB

print(f"BAR0 Size: {size} bytes ({size/1024} KB)")
```

**Result: BAR0 is 8 KB**
### Step 5: Restore Original Value
```bash
# Write back the original value
sudo chipsec_util pci write 0 14 3 0x10 0x3D1C4004 4
```

**Expected output:**
```
[*] Writing 0x3D1C4004 to PCI configuration register 0x10 at B:D.F 00:14.3
```
### Step 6: Verify Restoration
```bash
# Confirm the value is restored
sudo chipsec_util pci read 0 14 3 0x10 4
```

**Expected output:**
```
[*] PCI 00:14.3 +0x10: 0x3D1C4004
```

Value restored, but WiFi still broken until reboot!

```bash
sudo reboot
```
---
https://www.youtube.com/watch?v=RivKFvUjiFg

#lab
