# Warning!

# This optional lab could brick your machine!!! Proceed at your own risk!

If you mess this up (e.g. by putting in the wrong FADDR), you could brick your machine! Ideally do this only on a system which you can afford to brick or for which there’s a known way to recover it (like dual-BIOS machines, or the Optiplex 7010/9010 where physical reflashing (and thus recovery) will be covered in Arch4032). The Optiplex 7010/9010 are also desirable for this lab because they are old and vulnerable, so you have to do less work to get around access controls.

# Locate Your SPI MMIO Registers

You first need to find the SPIBAR. You should already have this written down in your Arch4001-cheat-sheet.txt, and you should have already done the “read from BIOS” version of this lab earlier in the class if you’re going to do this one.

# Find a safe target.

You’ll need to pick an address to write. However, by now you should know that you might have things like flash descriptor permissions marking the flash descriptor as non-writable, Protected Range Registers marking portions of the BIOS region as non-writable, or BIOSWE/WPD & BLE/LE making it so that you can’t set the BIOS to be writable. For the PRRs and BLE/LE, if they are set and would be an impediment, you could of course re-examine whether any of the bypasses on the threat tree are applicable.

As you probably have a UEFI system, the most likely place which will simply not be protected by PRRs is the NVRAM region. This is also generally a good target because you can safely put your own content there than no one else depends on. You can google for how to set a UEFI NVRAM variable on your particular OS (it’s outside of the scope of this class, but would be covered in future Arch402X UEFI classes.) You can set an NVRAM variable to e.g. 4 bytes of 0xFF. Then you can dump your BIOS again and look at it in UEFITool, which has the capability to parse UEFI variables, to find the particular offset in the flash for those 4 bytes. (You’d know they were your 4 bytes based on the name you give the variable.)

If your BIOS is not particularly locked down, or the locks are bypassable, and you choose to target something other than a self-created nvram variable, for now, make sure it is all 0xFFs.

# Follow the Sequence

Using RWE or Chipsec, follow the sequence outlined in the slides covering writing the address to write into FADDR, setting the type to write, etc.

# Confirm the Result

Dump the entire flash again. If all goes according to plan, you should see the data that was in your FDATA0-N register(s) got copied into the address you specified, in the new flash dump.

# Well that’s great BUT…

I told you to pick a location with all 0xFFs for a reason…

It turns out there’s an interesting property of flash built out of NOR logic gates (aka “NOR flash” which is what your BIOS is, as opposed to “NAND flash” which is what a typical SSD or “flash drive” uses). The property is that it’s easy to set a 1 -> 0, but hard to set from 0 -> 1. Consequently if you tried to write 0x00 -> 0x41, you would so no change. But if you tried to write 0xFF -> 0x41, you would see the change, because all you’re doing is setting a few 1s to 0, you’re not setting any 0s to 1.

To set a 0 -> 1 requires an “erase”. And in general, most chips aren’t going to let you erase just 1 or 4 bytes. You have to erase an entire “block”. A block can be from 256 bytes to 64 KB. On 5-9 series PCHs, the size of the block will be given in the “HSFS.BERASE” field, and you will set the “HSFC.FCYCLE” to 11b for “block erase”. On 100 series and newer PCHes, first of all, I don’t have one to test on, so there’s no guarantee what I’m saying is accurate :P. But in general RTFM indicates that you choose a block size by setting BIOS_HSFSTS_CTL.FCYCLE to 11b or 100b for a 4KB or 64KB block erase respectively.

So if you want to practice writing an _arbitrary location to an arbitrary value_, then you need to supplement your read steps as follows:

1. Read all the data for the entire block size that will be erased, into a buffer in memory.
2. Modify the buffer copy to have the change you want.
3. Erase the block.
4. Write the modified buffer back to the block.

Obviously all that would be easier via a custom kernel driver, but that’s out of scope for this class too :) Only doing it the hard way is in scope!

# Confirm the Result

And maybe that worked, and maybe you have a system that won’t boot anymore ;). Can’t say I didn’t warn you :P

#lab
