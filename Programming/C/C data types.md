Data types specifies the size and type of information the variable will store.

| Sr.No. | Types & Description                                                                                                                                                            |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1      | **Basic Types**<br><br>They are arithmetic types and are further classified into: (a) integer types and (b) floating-point types.                                              |
| 2      | **Enumerated types**<br><br>They are again arithmetic types and they are used to define variables that can only assign certain discrete integer values throughout the program. |
| 3      | **The type void**<br><br>The type specifier _void_ indicates that no value is available.                                                                                       |
| 4      | **Derived types**<br><br>They include (a) Pointer types, (b) Array types, (c) Structure types, (d) Union types and (e) Function types.                                         |
### Integer data types
| Type           | Storage size | Value range                                          |
| -------------- | ------------ | ---------------------------------------------------- |
| char           | 1 byte       | -128 to 127 or 0 to 255                              |
| unsigned char  | 1 byte       | 0 to 255                                             |
| signed char    | 1 byte       | -128 to 127                                          |
| int            | 2 or 4 bytes | -32,768 to 32,767 or -2,147,483,648 to 2,147,483,647 |
| unsigned int   | 2 or 4 bytes | 0 to 65,535 or 0 to 4,294,967,295                    |
| short          | 2 bytes      | -32,768 to 32,767                                    |
| unsigned short | 2 bytes      | 0 to 65,535                                          |
| long           | 4 or 8 bytes | 4 bytes on Windows/32-bit, 8 bytes on 64-bit Linux/macOS: -9223372036854775808 to 9223372036854775807 |
| unsigned long  | 4 or 8 bytes | 0 to 18446744073709551615 (8 bytes)                  |
### Floating-Point data types
| Type        | Storage size | Value range            | Precision         |
| ----------- | ------------ | ---------------------- | ----------------- |
| float       | 4 byte       | 1.2E-38 to 3.4E+38     | 6 decimal places  |
| double      | 8 byte       | 2.3E-308 to 1.7E+308   | 15 decimal places |
| long double | 10 bytes (stored in 12 or 16)      | 3.4E-4932 to 1.1E+4932 | 19 decimal places |
### User defined data type
there are 4 user defined data types in C struct, union, enum, typedef
#### Struct
struct let you store different data types in one variable.
```
struct student { 
	char name[20]; 
	int marks, age; 
};
```
#### Union
a union is a special case of struct where the size of union variable is not the sum of sizes of individual elements as in struct but it corresponds to the largest size among individual elements. Hence only one of elements can be used at a time.
```
union ab { 
	int a; 
	float b; 
};
```
#### enum
Used to create a type with a set of **named integer constants**.
```
enum Day { MON, TUE, WED, THU, FRI, SAT, SUN };
```
#### typedef
Used to create a **new name** (alias) for an existing type.
`typedef unsigned long ulong;`
Now you can write:
`ulong x = 20;`
### Void data type
| Sr.No | Types & Description                                                                                                                                                                                                                                    |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1     | **Function returns as void**<br><br>There are various functions in C that do not return any value or you can say they return **void**. A function with no return value has the return type as **void**. For example, **void exit (int status);**       |
| 2     | **Function arguments as void**<br><br>There are various functions in C which do not accept any parameter. A function with no parameter can accept a void. For example, **int rand(void);**                                                             |
| 3     | **Pointers to void**<br><br>A pointer of type void * represents the address of an object, but not its type. For example, a memory allocation function void ***malloc( size_t size );** returns a pointer to void which can be casted to any data type. |
### Array data type
An array is a collection of multiple values of same data type stored in consecutive memory locations. The size of array is mentioned in square brackets []. For example,
`int marks[5];`

Arrays can be initialized at the time of declaration. The values to be assigned are put in braces.
`int marks[ ]={50,56,76,67,43};`

C also supports multi-dimensional arrays.
### Pointer data type
 pointer is a special variable that stores address or reference of another variable/object in the memory. The name of pointer variable is prefixed by asterisk (*). The type of the pointer variable and the variable/object to be pointed must be same.

int x;  
int *y;  
y = &x;

Here, "y" is a pointer variable that stores the address of variable "x" which is of "int" type.

## Extended types

Besides the basic types (`int`, `float`, `double`, `char`), C also gives you **extended keywords** (`short`, `long`, `unsigned`) to control how large the number is, or whether it can be negative:

|Type|Size*|Range (commonly)|Format Specifier|
|---|---|---|---|
|`short int`|2 bytes|-32,768 to 32,767|`%hd`|
|`unsigned int`|2 or 4 bytes|0 to 65,535 (2 bytes)  <br>0 to 4,294,967,295 (4 bytes)|`%u`|
|`long int`|4 or 8 bytes|-2,147,483,648 to 2,147,483,647 (4 bytes)  <br>-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 (8 bytes)|`%ld`|
|`long long int`|8 bytes|-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807|`%lld`|
|`unsigned long int`|4 or 8 bytes|0 to 4,294,967,295 (4 bytes)  <br>0 to 18,446,744,073,709,551,615 (8 bytes)|`%lu`|
|`unsigned long long int`|8 bytes|0 to 18,446,744,073,709,551,615|`%llu`|
|`long double`|8, 12, or 16 bytes|Implementation-dependent, but more precision than `double`|`%Lf`|

`unsigned` means the type can only store non negative values from 0 up to the maximum of the type

Example :
```
int normalInt = 1000;                       // standard int 
double normalDouble = 3.14;                 // standard double

short int small = -100;                     // smaller int
unsigned int count = 25;                    // only positive int
long int big = 1234567890;                  // larger int
long long int veryBig = 9223372036854775807; // very large int
unsigned long long int huge = 18446744073709551615U; // very large, only positive
long double precise = 3.141592653589793238L; // extended precision

printf("Normal int: %d\n", normalInt);
printf("Normal double: %lf\n", normalDouble);
printf("Small: %hd\n", small);
printf("Count: %u\n", count);
printf("Big: %ld\n", big);
printf("Very Big: %lld\n", veryBig);
printf("Huge: %llu\n", huge);
printf("Precise: %Lf\n", precise);
```

These extended types are mostly used when you need very specific control over memory usage or number ranges.

```
printf("Size of int: %zu bytes\n", sizeof(int));
printf("Size of double: %zu bytes\n", sizeof(double));
printf("Size of short int: %zu bytes\n", sizeof(short int));
printf("Size of unsigned int: %zu bytes\n", sizeof(unsigned int));
printf("Size of long int: %zu bytes\n", sizeof(long int));
printf("Size of long long int: %zu bytes\n", sizeof(long long int));
printf("Size of unsigned long long int: %zu bytes\n", sizeof(unsigned long long int));
printf("Size of long double: %zu bytes\n", sizeof(long double));

Size of int: 4 bytes
Size of double: 8 bytes
Size of short int: 2 bytes
Size of unsigned int: 4 bytes
Size of long int: 4 bytes      // Windows; 8 bytes on 64-bit Linux
Size of long long int: 8 bytes
Size of unsigned long long int: 8 bytes
Size of long double: 16 bytes
```

note : fixed width types for exact control

## Numeric types

`int` is used to store whole number without decimals.
`float` or `double` are used to store floating point numbers with decimals.
##### int
```
int myNum = 1000;  
printf("%d", myNum);
```
##### float
```
float myNum = 5.75;  
printf("%f", myNum);
```
##### double
```
double myNum = 19.99;  
printf("%lf", myNum);
```

### Float vs Double
The **precision** of a floating point value indicates how many digits the value can have after the decimal point. The precision of `float` is six or seven decimal digits, while `double` variables have a precision of about 15 digits. Therefore, it is often safer to use `double` for most calculations - but note that it takes up twice as much memory as `float` (8 bytes vs. 4 bytes).
### Scientific numbers
In C, you can write very large or very small floating-point numbers using scientific notation.

This is done using the letter `e` (or `E`), which stands for "times 10 to the power of".

For example, `35e3` means **35 × 10³** = **35000**.

This is useful for writing numbers in a shorter way. Especially when working with scientific values or large-scale data.
```
float f1 = 35e3;   // 35 * 10^3 = 35000  
double d1 = 12E4;  // 12 * 10^4 = 120000  
  
printf("%f\n", f1);  
printf("%lf", d1);
```

## sizeof

The memory size of a variable varies depending on the type that refers on how much space a type occupies in the computers memory.

```
sizeof(type or variable);
```

|Data Type|Size|
|---|---|
|`int`|2 or 4 bytes|
|`float`|4 bytes|
|`double`|8 bytes|
|`char`|1 byte|
```
int myInt;  
float myFloat;  
double myDouble;  
char myChar;  
  
printf("%zu\n", sizeof(myInt));  // 4
printf("%zu\n", sizeof(myFloat));  // 4
printf("%zu\n", sizeof(myDouble));  // 8
printf("%zu\n", sizeof(myChar));  // 1
```

Note that we use the `%zu` format specifier to print the result, instead of `%d`. This is because the compiler expects the `sizeof` operator to return a value of type `size_t`, which is an unsigned integer type. On some computers it might work with `%d`, but it is safer and more portable to use `%zu`, which is specifically designed for printing `size_t` values.

#### Why Should I Know the Size of Data Types?

Knowing the size of data types helps you understand how much memory your program uses. This is important when writing larger programs or working with limited memory, because it can affect both performance and efficiency.

For example, the size of a `char` type is 1 byte. Which means if you have an array of 1000 `char` values, it will occupy 1000 bytes (1 KB) of memory.

Using the right data type for the right purpose will **save memory** and **improve the performance** of your program.
