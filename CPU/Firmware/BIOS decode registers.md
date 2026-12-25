"The hardware just automatically translates all accesses to memory at `0xFFFFFFF0` to flash accesses instead"

This address region is typically mapped to **firmware ROM** rather than RAM. On modern systems, this is indeed the **SPI flash chip** that contains your UEFI/BIOS firmware.

- **Memory-mapped I/O**: The chipset maps a region of the physical address space to the SPI flash chip
- **Top of memory**: The reset vector at 0xFFFFFFF0 falls within this mapped region
- **First instruction**: Usually a jump instruction that redirects to the actual firmware initialization code elsewhere in the flash

An SPI (Serial Peripheral Interface) flash component is a small, low-power, non-volatile memory chip used in computers and embedded devices to store essential code, such as the BIOS/UEFI firmware or bootloaders. It enables fast,4-wire serial communication (SCLK, CS, MOSI, MISO) for initializing hardware.

Some bits in registers have the power to control some memory -> SPI flash mappings. (depending on the Chipset used)
# Firmware Hubs
Before the existence of SPI flashes intel ws using firmware hubs and when looking at the data sheet we see the register `FWH_DEC_EN1` Firmware hub decode enable register (LPC 1/F-B31:F0)

![](../../Files/Attachments/Pasted%20image%2020260207045141.png)
# SPI and BIOS decode enable
this is still associated with the LPC device hardware despite the BIOS being on SPI bus

![](../../Files/Attachments/Pasted%20image%2020260207045038.png)

when these bit are set to 1 the addresses range are decoded in the SPI flash but see the second one can be modified R/W so we can change it.
# Where to look at
If you are running a 9 series PCH and earlier the LPC device will be the scope to look at for 100 series chipset the SPI flash will be look at.

Intel added a dedicated SPI device which take some stuff off the LPC device due to legacy reason and placing here where it is appropriate.

for different chips we will use different commands in order to disable the bit 4 seen earlier.

https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1/block-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@sequential+block@2afb2f1bfc794e3cb9e6e4d5b985060b/block-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@vertical+block@092821cf417b4e949c7a0d419e1aba6a
