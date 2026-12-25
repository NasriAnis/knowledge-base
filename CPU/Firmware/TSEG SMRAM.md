Now lets learn about TSEG :

![](../../Files/Attachments/Pasted%20image%2020260224054920.png)

Compatible SMM Space CSEG is still present in the 10th Gen Comet Lake datasheets and 11th Gen + only have TSEG and lose CSEG

![](../../Files/Attachments/Pasted%20image%2020260224055229.png)
we can see where TSEG and TOLUD are.

![](../../Files/Attachments/Pasted%20image%2020260224055404.png)

Looking at the definition of the TSEG and TOLUD registers :

![](../../Files/Attachments/Pasted%20image%2020260224055509.png)
In short TOLUD is the delimiter between RAM below and MMIO region above. 

![](../../Files/Attachments/Pasted%20image%2020260224055743.png)
This is the graphic data stolen to RAM

![](../../Files/Attachments/Pasted%20image%2020260224055836.png)
This stands for graphics translation table

![](../../Files/Attachments/Pasted%20image%2020260224055916.png)

In these registers we have lock bits because since SMRAM has very privileged code it has to be squeezed (if i can say that) and locked in place to not be susceptible of attacks like switch attacks. An attacker could move the base register write to the location and return the base at it place.

SMRAM : TSEGMB -> BGSM


![](../../Files/Attachments/Pasted%20image%2020260224060439.png)
