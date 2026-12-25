![](../../Files/Attachments/Pasted%20image%2020260219061540.png)

The other second major protection mechanism is the write protect that covers the entire range of the flash and over written by a system management interrupt SMI.

this allows the protection of the entire flash chip with system management code having the option to determine whether or not a request to unlock the BIOS flash for writing will be permitted.

this mechanism is mediated by the BIOS control register in the LPC device bus 0 device 31 function 0 offset 0xDC :

![](../../Files/Attachments/Pasted%20image%2020260219062402.png)

If the BIOS lock enable is set to 1 then every attempt to set BIOSWE = 1 will cause an SMI, the expectation is that the SMI handler must decide whether to allow the write or deny it (e.g allows it if it knows the BIOS updater is running right now, or if the write is to NVRAM variable range)

note that there is a difference between trying to set something and it doesn't set at all or it sets and it resets because of SMM in an attack vector view

for 100 series :

![](../../Files/Attachments/Pasted%20image%2020260219062945.png)

BIOS_CNTL.BLE -> BC.LE
BIOS_CNTL.BIOSWE -> BC.WPD
