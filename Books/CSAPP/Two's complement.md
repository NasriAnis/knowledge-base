From a bit vector we can also Two's complement encode it, using the `B2T` function :
![Pasted image 20260618084641](../../Files/Attachments/Pasted%20image%2020260618084641.png)

Here the most significant bit `X w-1` is called the sign bit and its weight is of the part we added at the left.

and here is the figure it represent :
![Pasted image 20260618084856](../../Files/Attachments/Pasted%20image%2020260618084856.png)

example:
```
B2T 4([1011]) = −1 . 2^3 + 0 . 2^2 + 1 . 2^1 + 1 . 2^0 =  −5
```

`TMin` is given by the value of `-2^(w-1)` the most significant bit set to 1 and all other bits to zero: 1000...

in the other hand `Tmax` :
![Pasted image 20260618085211](../../Files/Attachments/Pasted%20image%2020260618085211.png)

that is : `2^(w-1) -1`

### Note
The two's-complement range is asymmetric: there is one more negative value than positive values, from that we have the equation :  `|TMin| = |TMax| + 1` (this is due to the sign bit being used in the `TMin` and always set to zero in `Tmax`) and also ` UMax = 2TMax + 1`

![Pasted image 20260618090055](../../Files/Attachments/Pasted%20image%2020260618090055.png)

There's libraries that define and make data types the same across devices possible like the `limits.h` (defines constants `INT_MAX`, `INT_MIN`, and `UINT_MAX` describing the ranges of signed and unsigned integers. For a two’s-complement machine in which data type int has w bits, these constants correspond to the values of `TMaxw` , `TMin` w , and `UMaxw`), `stdint.h` etc more on that in [here](C%20integer%20limits%20and%20stdint.md).

Example of two's complement representation :
![Pasted image 20260618091551](../../Files/Attachments/Pasted%20image%2020260618091551.png)
