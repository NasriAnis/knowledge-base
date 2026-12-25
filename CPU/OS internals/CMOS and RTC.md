![](../../Files/Attachments/Pasted%20image%2020260201075239.png)

Some devices use an index / data pair for IO
- An offset is written to the index port to say what is the index in the notional array you wanna access
- Next a value is read from or written to that offset from the data port
- devices such as this are CMOS, PCI and the keyboard embedded controller on the dell E6400

for the picture we tryna read from port 70 (index) the immediate to write is 4. so we take 4 and output it to DX that is set to 70.

then if we want to read in from that 71 is taken that is the data port and written to DX and then run the IN instruction to read in a single byte from DX which is port 71 the data port and since we already set up the index in the previous step it knows that we try to read in a single byte for index 4 of the black box.

[5th-gen-core-family-platform-i-o-datasheet.pdf](https://www.intel.com/content/dam/www/public/us/en/documents/datasheets/5th-gen-core-family-platform-i-o-datasheet.pdf) which had RTC description screenshot. (Newer documents have it described differently, so the behavior & port listing doesn’t fit in a nice single screenshot.)

Mirror of the “Sticky finger & KBC Custom Shop” presentation by Alexandre Gazet [https://gitlab.com/XenoKovah/low-level_security_timeline/-/blob/main/hard-to-find-papers/gazet2011.pdf](https://gitlab.com/XenoKovah/low-level_security_timeline/-/blob/main/hard-to-find-papers/gazet2011.pdf). Video from RECON [here](https://archive.org/details/Sticky_Fingers_and_KBC_Custom_Shop).
## Real time clock / CMOS
- 14 bytes of date info + config registers
- followed by 114 bytes (+ an optional extra 128 bytes) of user accessible data
- it is static RAM = SRAM = CMOS-transistor-based RAM (as opposed to DRAM which is capacitor based.)
- it loses its content if power is removed, the coin cell battery.

accessing CMOS:
![](../../Files/Attachments/Pasted%20image%2020260201080526.png)


![](../../Files/Attachments/Pasted%20image%2020260201080616.png)

## Labs

https://www.youtube.com/watch?v=nez77AVYCOE
https://www.youtube.com/watch?v=ZSVlBEVYZCE
