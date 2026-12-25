Intel gives code names to the CPUs or PCHs so we have to know the code name to look the correct data sheet :

| Marketing Name                    | Year of release | Codename(s)                                                  | Short Codename          | Associated PCH  | PCH Codename              |
| --------------------------------- | --------------- | ------------------------------------------------------------ | ----------------------- | --------------- | ------------------------- |
| Intel Core i{3,5,7} Series (ICiS) | 2008            | Nehalem                                                      | Unknown                 | 5 Series        | Ibex Peak                 |
| ICiS 2nd Generation               | 2011            | Sandy Bridge                                                 | SNB                     | 6 Series        | Cougar Point              |
| ICiS 3rd Generation               | 2012            | Ivy Bridge                                                   | IVB                     | 7 Series        | Panther Point             |
| ICiS 4th Generation               | 2013            | Haswell                                                      | HSW                     | 8 Series        | Lynx Point                |
| ICiS 5th Generation               | 2014/2015       | Broadwell                                                    | BDW                     | 9 Series        | Wildcat Point             |
| ICiS 6th Generation               | 2015/2016       | Broadwell, Skylake                                           | BDW, SKL                | 100 Series      | Sunrise Point             |
| ICiS 7th Generation               | 2016/2017       | Skylake, Kaby Lake                                           | SKL, KBL                | 200 Series      | Union Point               |
| ICiS 8th Generation               | 2017/2018       | Kaby Lake, Coffee Lake, Amber Lake, Whisky Lake, Cannon Lake | KBL, CFL, AML, WHL, CNL | 200, 300 Series | Coffee Lake, Cannon Point |
| ICiS 9th Generation               | 2018            | Skylake, Coffee Lake                                         | SKL, CFL                | 300 Series      | Coffee Lake               |
| ICiS 10th Generation              | 2019            | Cascade Lake, Ice Lake, Comet Lake, Amber Lake               | CSL, ICL, CML, AML      | 400 Series      | Comet Lake                |
| ICiS 11th Generation              | 2020/2021       | Tiger Lake, Rocket Lake                                      | TGL, RKL                | 500 Series      | Rocket Lake               |
| ICiS 12th Generation              | 2021            | Alder Lake                                                   | ADL                     | 600 Series      | Alder Lake                |
| ICiS 13th Generation              | 2022            | Raptor Lake                                                  | RPL                     | 700 Series      | Raptor Lake               |
| ICiS 14th Generation | 2023 | Raptor Lake Refresh | RPL-R | 700 Series | Raptor Lake |
| Core Ultra Series 1 | 2023 | Meteor Lake | MTL | | |
| Core Ultra Series 2 | 2024/2025 | Lunar Lake, Arrow Lake | LNL, ARL | 800 Series (Arrow Lake) | |
| Nova Lake (marketing name to check) | 2026 | Nova Lake | NVL | | |
#check the last rows: Intel stopped using "15th generation" and later names. The codename table is derived from Wikipedia pages such as [https://en.wikipedia.org/wiki/Intel_Core](https://en.wikipedia.org/wiki/Intel_Core)
## Software Model

![](../../Files/Attachments/Pasted%20image%2020260205052715.png)
for us to understand we will take an old data sheet, this is back to the GMCH and ICH.

The CPU sees a PCI configuration windows that is an interface to these chunks of hardware inside, from the inside we care about :

- Device 0 : DRAM controller
We say device zero because its on PCI BUS 0, this is configured by the BIOS to define much of the memory map configuration to get access to other PCI devices configuring the set up of  SMM, PCI express base address register space PCIEXBAR etc

- Device 31 : LPC Interface Bridge
Present in PCIe BUS 0, Device 31, Function 0 low pin count Interface LPC, on the older systems that had a firmware hub they would have the access control bit of the firmware hub on the LPC device because the FH was found with the LPC.

Modern systems use a spi flash device still have this hardware that controls access control for the SPI flash device.

> **Note:** We reference this device a lot in this class but never for its use for LPC traffic, Only as a way to identify what kind of hardware this system is using.

we has this :
![](../../Files/Attachments/Pasted%20image%2020260205054118.png)

then after we has this :
![](../../Files/Attachments/Pasted%20image%2020260205054131.png)

after that :
![](../../Files/Attachments/Pasted%20image%2020260205054203.png)

note that is not about the LPC exists in the CPU itself. its just that in this case we have to look to CPU data sheets than PCH data sheets.
