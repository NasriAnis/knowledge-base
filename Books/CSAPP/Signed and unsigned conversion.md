The C programming language allows casting between different numeric data types, but this just change the interpretations of the bits it doesn't change the bit patterns themselves. This can lead to Error.

example :
```c
short int v = -12345;
unsigned short uv = (unsigned short) v;
printf("v = %d, uv = %u\n", v, uv);

// result : v = -12345, uv = 53191
```

```c
unsigned u = 4294967295u; /* UMax */
int tu = (int) u; 
printf("u = %u, tu = %d\n", u, tu);

// result : u = 4294967295, tu = -1
```

In a more mathematical way, using the functions `U2B` and `T2B` that map integer representation to binary vectors we can define `T2U` (two's complement to unsigned) as `T2Uw(x)=B2Uw( T2Bw( x ) )`.

Similarly  the function `U2Tw` , defined as `U2Tw(x)= B2Tw( U2Bw(x) )`.

Any hex or binary value has different unsigned and twos representation, we also remark that these two representation when summed together gives the $2^w$ (the range).

---

**Function expression for `T2U`**, For x such that  TMinw ≤ x ≤ TMaxw :
![](../../Files/Attachments/Pasted%20image%2020260619201634.png)

if we compute the diff between B2U w (x) − B2T w (x), the weighted sums for bits from 0 to w − 2 will cancel each other, leaving a value $B2U_w(x) − B2T_w(x) = x_{w−1}(2^{w−1} − (−2^{w−1})) = x_{w−1}2^w$. This gives a relationship $B2U_w(x) = B2T_w(x) + x_{w−1}2^w$. We therefore have :

$B2U_w(T2B_w(x)) = T2U_w(x) = x + x_{w−1}2^w$ where bit $x_{w−1}$ determines whether or not x is negative, giving the two cases above.

example : $T2U_{16}(−12345) = −12345 + 2^{16} = 53191$, $T2U_w(−1) = −1 + 2^w = UMax_w$.

We also note that when doing `T2U` if a value is positive then it doesn't change during the translation but when its negative this later increase significantly by $2^w$. (as these figures show).

![](../../Files/Attachments/Pasted%20image%2020260619205410.png)

---

**Function representation of `U2T`:**
![](../../Files/Attachments/Pasted%20image%2020260621100806.png)

![](../../Files/Attachments/Pasted%20image%2020260621100838.png)

---

**Summary**:
The conversion between U to T and vice versa :
- 0 <= x <= `TMaxw` : both `T2U(x) = x` and `U2T(x) = x` (number in this range has similar representations)
- For value outside the range above it s either add $2^w$ `T2U` or subtract `U2T`

Note :
The closest number to zero in `T` is the largest number in `U` :  $T2U_w(−1) = −1 + 2^w = UMax_w$ 

The most negative number maps to an unsigned number just outside the range of positive two’s-complement numbers :  $T2U_w(TMin_w) = −2^{w−1} + 2^w = 2^{w−1} = TMax_w + 1$

## In C

Before C23 the C standard did not require two's complement for negative numbers, but practically every machine uses it (C23 now requires it).

Generally most numbers are signed by default unless specified as unsigned using the `u` or `U` : `12345U` or `0x123u`

C allows conversion between types (type casting) explicitly or implicitly and these conversions follow the `T2U` and `U2T` functions we saw earlier. Similarly `printf` print numeric value depending on the directive given to it `%d`, `%u`, `%x` etc more on that in [here](C%20integer%20limits%20and%20stdint.md).

---

When doing operations such as (`<`, `>`)on signed and unsigned values C implicitly casts the signed argument to unsigned and performs the operation.
