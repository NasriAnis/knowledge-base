---
title: 3- Unsigned encoding
updated_at: 1789038195
tags: []
pinned: false
links: []
original_ext: null
---
From a bit vector we can make the operation `B2U` (binary to unsigned) using this formula : 
![Pasted image 20260618083557](../../Files/Attachments/Pasted%20image%2020260618083557.png)

for a vector : `x = [xw−1, xw−2, . . . , x0 ]:` (with `w` the number of bits, and `x_i` the bit at position `i`)

example: 
```
B2U 4 ([0001]) = 0 . 2^3 + 0 . 2^2 + 0 . 2^1 + 1 . 2^0 = 1
```

We can represent this calculation this way : (depending on the place of the digit and if his value is 1 we add the number he encodes).
![Pasted image 20260618084409](../../Files/Attachments/Pasted%20image%2020260618084409.png)

We can calculate also `UMax` of any bit vector represented using w bits :
![Pasted image 20260618084133|293](../../Files/Attachments/Pasted%20image%2020260618084133.png)

that is equal to 2^w -1.
