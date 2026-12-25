## LPC device ID

we will search for my LPC controller information

First in  Linux i will use this command :
``` 
$ lspci -ns 00:1f.00         
00:1f.0 0601: 8086:519d (rev 01)
```

the second value `519d` is the LPC Device ID, 8086 is the vendor ID intel.

then from this site : https://pci-ids.ucw.cz/, i will download the list : (This is a public repository of all known ID's used in PCI devices: ID's of vendors, devices, subsystems and device classes. It is used in various programs (e.g., [The PCI Utilities](http://mj.ucw.cz/sw/pciutils/)) to display full human-readable names instead of cryptic numeric codes.)

from there i find :
```
519d  Raptor Lake LPC/eSPI Controller
	1028 0c06  Precision 3580
```

In the PCI.IDS Database Structure:
```
[Device ID]  [Device Name]
    [Subsystem Vendor] [Subsystem Device]  [Product Name]
```

So when you run `lspci -nn` on a **Dell Precision 3580**, you'd see:
```
00:1f.0 0601: 8086:519d (rev 01)
        Subsystem: 1028:0c06
```

but since i don't have this device we don't care its just an example.

after getting the device ID we have to search in each PCH series to find the corresponding range or number, for intel 10th series and higher you have to look into the on package.

Raptor lake LPC has the intel 700 series PCH on package series after researches in the data sheets present in the Firmware dock for class data sheet i found these :

![](../../Files/Attachments/Pasted%20image%2020260206163646.png)

My device ID fall to this ID range.

so i have a 700 series on package PCH, Raptor Lake LPC, 519d device ID. I will look at the series 700 PCH on package series data sheet.

https://www.youtube.com/watch?v=hHZZLuMyCHY

## DRAM controller ID

we will get the memory controller ID :

Use the same method you used to look up the LPC Device ID, and instead access 2 bytes at bus 0, device 0, function 0, offset 2. (As opposed to device 31 for the LPC device.)

```
lspci -ns 00:00.00       
00:00.0 0600: 8086:a708 (rev 01)
```

the ID is `a708`.

when looking in the PCI ID repository :
```
a708  Raptor Lake-P/U 2p+8e cores Host Bridge/DRAM Controller
```

Since its an `a708` i will look at the 13th and 14th gen data sheet.

https://www.youtube.com/watch?v=RR74JwlDiI0

#lab
