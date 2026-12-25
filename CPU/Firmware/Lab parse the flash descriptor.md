First we load our binary to a hex editor like IMHEX or UEFITOOL, We open the manual and search for the 22.2 section talking about the flash descriptor content.
# 1- Locating region base addresses
#### FDBAR

We will first locate FDBAR that is the signature of the device and should be equal to 0x0FF0A55A :

![](../../Files/Attachments/Pasted%20image%2020260217132720.png)

from there we can locate other component, from there the incoming region is a FDBAR  + 0x4 (32 bit size) since this is in little endian the value : `03 01 04 03` is `03 04 01 03` :

![](../../Files/Attachments/Pasted%20image%2020260217132859.png)

#### FCBA Component region

from the data sheet this is the flash descriptor register Flash map 0, at bit `[7:0]` we can find the FCBA flash component base address.

So its the byte `0x3` 

![](../../Files/Attachments/Pasted%20image%2020260217133051.png)

from there we see that the byte `0x3` are identified in `[11:4]` and the bits `[3:0]` are all zeros (shifted left by 4), the base address is then :

`0x3` --> `11` -- Shifted left by 4 --> `110000` -- that gives address --> `0x30`
#### Flash Region address

At bit `[23:16]` we have the byte : `0x04`, same process as the FCBA shifted left by 4 address is a `0x40`.
#### Flash master section address FMBA

For this we will jump at FDBAR + 0x8 (32 bit value) :

![](../../Files/Attachments/Pasted%20image%2020260217135105.png)

and from the documentation the base address of the Master region is at bits `[7:0]`, parsing the 32 bits value we get `0x06` shifted left by 4 address : `0x60`
#### Soft straps address FISBA

At bits `[23:16]` we get `0x10` translated and shifted as before address : `0x100`
# Finding how many Flash chips are there

For this we have to look at the 32 bit value at FDBAR + 004h at bits `[9:8]` :

![](../../Files/Attachments/Pasted%20image%2020260217133051.png)

if the bit is 1 then there is 2 components if its 0 there is only 1, at byte `0x01` its the first bit : 1, there is 2 components then.
# Finding how many Flash regions are there

For this we have to look at the 32 bit value at FDBAR + 004h bit `[26:24]`, so bit `[2:0]` of this byte 0x03 = `011` = 3 and Since NR is 0s-based, the actual number of regions is NR + 1 = 4 regions.
# Finding the number of SPI bus Masters 

this is at FLMAP1 32 bit value at FDBAR + 008h bits `[10:08]` for the value `0x02` that is `10` = 2 + 1 = 3 masters since its 0 based.
# Finding component 1 and 2 size

These are found in FLCOM Flash Components Register at FCBA + 000h 32 bits in size a bits :

![](../../Files/Attachments/Pasted%20image%2020260217142540.png)

the address of FCBA is at `0x30` found previously :

![](../../Files/Attachments/Pasted%20image%2020260217142714.png)

so for the first byte : `0x1C` we will parse he desired bites :

`0x1C` --> `11100` --> `[2:0]` = `100` (8MB) and `[5:3]` = `11` (4MB)
# Finding BIOS region base and limit

from the manual we see :

![](../../Files/Attachments/Pasted%20image%2020260218185539.png)

with FRBA :

![](../../Files/Attachments/Pasted%20image%2020260218185605.png)

Locate FRBA (Flash Region Base Address), The descriptor signature `5A A5 F0 0F` is at offset `0x10`, so `FLMAP0` is at `0x14`:

- Bytes: `03 01 04 03` → little-endian = `0x03040103`
- FRBA = bits 23:16 = `0x04` → actual address = `0x04 << 4` = **`0x40`**

Read FLREG1 (BIOS region register) at FRBA + 0x04 = 0x44, From the hex dump at line `0x40`:

```
00 00 00 00 | 00 06 FF 0B | ...
  FLREG0         FLREG1
```

Bytes at `0x44–0x47`: `00 06 FF 0B` → little-endian = `0x0BFF0600`

Decode the register

| Field        | Bits  | Value    | Actual Address                        |
| ------------ | ----- | -------- | ------------------------------------- |
| Region Base  | 12:0  | `0x0600` | `0x600 << 12` = `0x600000`            |
| Region Limit | 28:16 | `0x0BFF` | `(0xBFF << 12) \| 0xFFF` = `0xBFFFFF` |

![](../../Files/Attachments/Pasted%20image%2020260218185619.png)
#### Why OR with 0xFFF?

The **Region Limit** field stores bits **24:12** of the address — the upper portion only. The lower 12 bits (bits 11:0) are **not stored** because regions are always aligned to **4KB (0x1000) boundaries**.

The limit defines the **last 4KB page** of the region. Since you want the **last addressable byte** of that page (not the first byte of it), those implicit lower 12 bits are all **1s** — meaning you fill them in as `0xFFF`.

Think of it this way:

- `0xBFF << 12` = `0xBFF000` → this is the **start** of the last page
- `0xBFF000 | 0xFFF` = `0xBFFFFF` → this is the **last byte** of that last page
# Finding the management engine ME base and limit

from the manual we see :

![](../../Files/Attachments/Pasted%20image%2020260218190046.png)

![](../../Files/Attachments/Pasted%20image%2020260218190206.png)

same as before base address is 0x5000 and limit 0x5FFfff


in the documentation this is written :

![](../../Files/Attachments/Pasted%20image%2020260218192738.png)

so when we go check :

![](../../Files/Attachments/Pasted%20image%2020260218193455.png)

From the hex dump line `0x50`: `FF 1F 00 FF ...`

First 4 bytes little-endian → **`0xFF001FFF`**

Decode :

| Field        | Bits  | Raw value           |
| ------------ | ----- | ------------------- |
| Region Base  | 12:0  | **0x1FFF** (all 1s) |
| Region Limit | 28:16 | **0x000** (all 0s)  |

Apply the rule, The spec states a region is **disabled** when:

> Region Base = all 1's, Region Limit = all 0's (so that base > limit)

`0x1FFF > 0x000` → region is disabled

#check the bytes above: `0xFF001FFF` gives a limit of `0x1F00`, not 0.

#lab
