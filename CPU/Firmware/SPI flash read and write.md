video : https://www.youtube.com/watch?v=HjZBOMSk8vU

Lets dive deeper inside the SPIBAR MMIO registers :

![](../../Files/Attachments/Pasted%20image%2020260215184745.png)

![](../../Files/Attachments/Pasted%20image%2020260215184851.png)

Flash read sequence :
- Enter an address to read
- Enter a size to read
- Set the flash cycle type to `read`
- Check if no one is using it if not execute
- wait until the status says its done (can be slow because flash are slow)
- Read the data from the flash Data registers (FDATA0-FDATAN) from 0 to N up to 64 bytes 32 bits at a time.

Flash write sequence :
- Enter address to write
- Enter a size to write
- Write the data to the flash data registers (FDATA0-FDATAN)
- Set the flash cycle type to `write`
- Make sure that BIOS write enable is set to 1 [BIOS lock enable (BLE)](BIOS%20lock%20enable%20%28BLE%29.md) 
- Check if no one is using it if not execute
- wait for the status says its done

Now lets dig deeper to the meaning of every step :
##### Enter an address to read :

![](../../Files/Attachments/Pasted%20image%2020260215185550.png)

![](../../Files/Attachments/Pasted%20image%2020260215185600.png)

We said before that SPI protocol only supports 24 bit addressing so we should get access of 16 MB of space but also the Intel hardware allows for concatenating two SPI flash chips.

So when talking of FLA think of it as a concatenation of up to two SPI flash chips that the hardware supports.

For a 100 series chipset :

![](../../Files/Attachments/Pasted%20image%2020260215190016.png)

![](../../Files/Attachments/Pasted%20image%2020260215190031.png)
##### Enter a size to read

![](../../Files/Attachments/Pasted%20image%2020260215190121.png)

![](../../Files/Attachments/Pasted%20image%2020260215190139.png)

100 series :
![](../../Files/Attachments/Pasted%20image%2020260215190206.png)

![](../../Files/Attachments/Pasted%20image%2020260215190222.png)
##### Set the flash cycle type to read

![](../../Files/Attachments/Pasted%20image%2020260215190317.png)

![](../../Files/Attachments/Pasted%20image%2020260215190327.png)

100 series :
![](../../Files/Attachments/Pasted%20image%2020260215190457.png)

![](../../Files/Attachments/Pasted%20image%2020260215190510.png)
##### Execution
![](../../Files/Attachments/Pasted%20image%2020260215190641.png)

![](../../Files/Attachments/Pasted%20image%2020260215190707.png)

100 series :
![](../../Files/Attachments/Pasted%20image%2020260215190734.png)

![](../../Files/Attachments/Pasted%20image%2020260215190749.png)
##### Wait for status
![](../../Files/Attachments/Pasted%20image%2020260215190823.png)

![](../../Files/Attachments/Pasted%20image%2020260215190834.png)
behind the mouse is FDONE.

![](../../Files/Attachments/Pasted%20image%2020260215190850.png)

if someone is using the hardware sets this :
![](../../Files/Attachments/Pasted%20image%2020260215190901.png)

100 series :
![](../../Files/Attachments/Pasted%20image%2020260215191011.png)

![](../../Files/Attachments/Pasted%20image%2020260215191027.png)
 same as before.
##### Read output from flash data registers
![](../../Files/Attachments/Pasted%20image%2020260215191110.png)

![](../../Files/Attachments/Pasted%20image%2020260215191135.png)

![](../../Files/Attachments/Pasted%20image%2020260215191147.png)
Additional space in memory.

100 series :
![](../../Files/Attachments/Pasted%20image%2020260215191245.png)

![](../../Files/Attachments/Pasted%20image%2020260215191309.png)

## Read sequence video

video (if its not visible you will have to clone the full repo) or https://youtu.be/nCWmPeF6Mis :

![](../../Files/Attachments/2026-02-15%2019-21-47.mkv)
