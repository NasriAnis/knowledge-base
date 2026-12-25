## Scalar types

A scalar type represents a single value : integers, floating-point numbers, Booleans, and characters.

## Integers

| Length                 | Signed  | Unsigned |
| ---------------------- | ------- | -------- |
| 8-bit                  | `i8`    | `u8`     |
| 16-bit                 | `i16`   | `u16`    |
| 32-bit                 | `i32`   | `u32`    |
| 64-bit                 | `i64`   | `u64`    |
| 128-bit                | `i128`  | `u128`   |
| Architecture-dependent | `isize` | `usize`  |

Integer literals :

|Number literals|Example|
|---|---|
|Decimal|`98_222`|
|Hex|`0xff`|
|Octal|`0o77`|
|Binary|`0b1111_0000`|
|Byte (`u8` only)|`b'A'`|
Number literals can also use `_` as a visual separator to make the number easier to read, such as `1_000`, which will have the same value as if you had specified `1000`.

![](../../Files/Attachments/Pasted%20image%2020260426134733.png)

## Floating point

| length | mnemonic |
| ------ | -------- |
| 64 bit | f64      |
| 32 bit | f32      |
the default is `f64`.

## Numeric operations

list of operators : https://doc.rust-lang.org/book/appendix-02-operators.html

## Boolean

1 byte in size either `true` or `false`.

mnemonic : `bool`

## Character

mnemonic : `char`

For characters we use single quotation marks `'` compared to strings that use double `"`.

char type is 4 bytes in size.

## Compound types

_Compound types_ can group multiple values into one type. Rust has two primitive compound types: tuples and arrays.

## Tuple

a tuple is a way to group different variables (of different types) into a compound type that cant grow or shrink :

```
let tup: (i32, f64, u8) = (500, 6.4, 1); // we explecitly declared the types
```

the variable `tup` binds into the entire tuple. to get variable out we can use pattern matching :

```
let tup = (500, 6.4, 1); // implicit type declaration
let (x, y, z) = tup;// destructuring
println!("The value of y is: {y}");
```

We can also access a tuple element directly by using a period (`.`) followed by the index of the value we want to access :

```
let x: (i32, f64, u8) = (500, 6.4, 1); 
let five_hundred = x.0; 
let six_point_four = x.1; 
let one = x.2;
```

### `unit` tuples

```
let x: () = ();  // () on the left is the TYPE, () on the right is the VALUE
```

In Rust, `()` is called the **unit type**, and it serves as the "nothing meaningful to return" value. It's a zero-sized type it carries no data and takes up no memory.

Here's the core reason it needs to exist: Rust requires every expression to have a type

The type system has no concept of "nothing". Every function must return _something_, every expression must evaluate to _something_. So when there's genuinely nothing meaningful to return, `()` fills that slot.

## Array

All elements has to have the same type, and in rust arrays have fixed size.

```
let a = [1, 2, 3, 4, 5];
```

Data inside arrays are allocated on the stack (as the other previous types) rather than the heap.

(A vector is a similar collection type provided by the standard library that _is_ allowed to grow or shrink in size because its contents live on the heap.)

we can write array types this way :

```
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

we can initialize an array by specifying the initial value, followed by a semicolon, and then the length of the array in square brackets :

```
let a = [3; 5];
// same as : let a = [3, 3, 3, 3, 3];
```

### Array element access

```
let a = [1, 2, 3, 4, 5]; 

let first = a[0]; 
let second = a[1];
```

### Invalid array element access

When you attempt to access an element using indexing, Rust will check that the index you’ve specified is less than the array length. If the index is greater than or equal to the length, Rust will panic. This check has to happen at runtime, especially in this case, because the compiler can’t possibly know what value a user will enter when they run the code later.
