## Fixed ports

To learn about those we need to look at the Chipsets documentations.

IO address space consists of two ranges or types of access:
- Fixed : addresses / peripherals cannot be relocated, but can be disabled in some instance.
- Variable : can be relocated and assigned a particular port by the software, BIOS and OS and are still mapped to the same particular peace of hardware.
### Fixed IO Ports
Port IO is a gateway to a black box, the addresses depend on the PCH implementation in a system. On the other side of each port address/range there is a different hardware device.

device interaction and behavior will differ between devices, this is why it can be difficult to decipher when analyzing.

Search in the corresponding PCH data sheet for the Fixed I/O range decode by PCH. The docs can be unclear don't worry.
### I/O Address Space Issues
* There's a lot of devices which are mapped to fixed IO address space
* The space is fragmented
* Figuring out which devices are actually behind the curtain is difficult
* This is why Intel recommends these days that devices map their interfaces to memory rather than IO address space
### For 8042 Intel

| I/O address | utilisation                                                         |
| ----------- | ------------------------------------------------------------------- |
| 60h         | Keyboard controller data port                                       |
| 64h         | command/status port                                                 |
| 70h         | CMOS real time clock also Non maskable interrupts NMI               |
| b2h-b3h     | Power management causing system management interrupts to invoke it. |
 
We covered ports 70 ... and accessing the RTC/CMOS in arch 2001 [CMOS and RTC](../OS%20internals/CMOS%20and%20RTC.md).

https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1/block-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@sequential+block@443eac63900445c3a7e5ae0183850918/block-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@vertical+block@45562d4fc7944b4e8a27e3567d57d4bc

## Variable ports

Same range as fixed, on the other side of each port address/range there is a peripheral device. Device interaction and behavior will differ between devices.

The hardware does not check for overlap the result is that it become unpredictable when overlapping and this has been used for virtualization attack.

when looking at the PCHs data sheets we find a table about variable I/O decode ranges, the ones that interest us are the ACPI and TCO :
- ACPI : Advanced configuration and power interface
- TCO : Total Cost of ownership hardware)

In order to support these specification there is a mappable range which provide access to a particular register to going to low power state etc (this is for ACPI) this gonna come up as a reference to PMBASE (Power Management Base Register) for ACPI and TCOBASE for TCO with a specified size in  bytes in the series of PCH that is used to access some amount of power management hardware.

TCO is linked with system management interrupts, case intrusion etc.
### Takeaway
It is recommended to use MMIO than port IO because there is a limited range some of the things are required and implemented as registers somewhere in the intel hardware that the BIOS or the OS would configure in order to set a particular port in order to access some configuration registers.

Hardware doesn't check for port overlap which can lead top unexpected behavior in the event of misconfiguration like for virtualization software. 

Example research on attacking virtualization systems via overlapping port IO: [https://web.archive.org/web/20160408094501/http://www.ssi.gouv.fr/archive/fr/sciences/fichiers/lti/pacsec2007-duflot-papier.pdf](https://web.archive.org/web/20160408094501/http://www.ssi.gouv.fr/archive/fr/sciences/fichiers/lti/pacsec2007-duflot-papier.pdf). “Programmed IO” is being used as a term that can mean “variable-range port IO” or “configurable memory-mapped IO”. Overall the paper will make more sense though later on after you’ve gone through the PCI section.

## Access styles

There are two Port IO styles when looking at BIOS code :

- Poke/Peek vs. Address/Data
##### Style1: Address/Data Two-port pair
Same as we saw in arch 2001 [CMOS and RTC](../OS%20internals/CMOS%20and%20RTC.md), we got the black box which is the Port IO peripheral and there is one port that specifies and address somewhere inside the black box and the next port specifies the data read from or to.

this style will be seen a lot in the context of Port IO access to [PCI and PCIe](PCI%20and%20PCIe.md) devices.
##### Style2: Poke/Peek

![](../../Files/Attachments/Pasted%20image%2020260208055017.png)

When talking in the context of a BIOS where everything is initialized, the CPU and BIOS will be doing some sort of poke to the black [Port IO ranges and styles](Port%20IO%20ranges%20and%20styles.md) sending commends and then reading back that data from that peripheral.

- `imm8` could be a command or data that is up to the interpretation by the device

this paradigm is that a single port maybe 8 or 32 bits is used which the right and reads are accessing the same port.
### Examples
![](../../Files/Attachments/Pasted%20image%2020260208055820.png)

we can see for example the part where :
```
mov dx, 0xcf8
mov eax, 0x8000f8f0
out dx, eax
```

there the BIOS moves a port to dx and a value to eax then use the out to write the value in the device across the port (Address) is setting an address and then  we can also see the corresponding (data) writing data out of that address. (0xCF8 and 0xCFC are the PCIe ports)

we can see a bunch of OUT instruction that writes data out to a particular port (poke)

![](../../Files/Attachments/Pasted%20image%2020260208060756.png)

![](../../Files/Attachments/Pasted%20image%2020260208060826.png)

![](../../Files/Attachments/Pasted%20image%2020260208060837.png)
### Inferences
- Port 128 (0x80) (uses poke/peek) is important because as we saw in the example a lot of BIOSes access that and its typically BIOS power-on self-test (POST) code output port used by engineers to figure out where something went wrong based on the last output.
- Port (0xCF8 and 0xCFC) are the PCIe port IO slots used before MMIO available to configure MMIO.

Port 0xCF9 :
- Name: **Reset Control Register (RCR / RC)**
- Access type: **Port-mapped I/O**
- Style: **Peek–poke (direct port)**
- Controlled by: **Chipset / Southbridge / PCH**
- Privilege: **Ring 0 only**

Port 0xB2/B3 :
- Style: **Peek–poke (direct port)**

in general if you see two ports being accessed which seem to be nearby each other, then it’s _probably_ Address/Data access style. Whereas if there doesn’t seem to be any relation between the ports, they’re probably just unrelated Poke/Peeks.

https://apps.p.ost2.fyi/learning/course/course-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1/block-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@sequential+block@4b78f0c773e9499592f7af9308e72fe4/block-v1:OpenSecurityTraining2+Arch4001_x86-64_RVF+2021_v1+type@vertical+block@fd237afc82bc44cb94cee514b9381985

## Black box

A black box in technology refers to **a system or component whose internal workings are not known or accessible to the user**.
