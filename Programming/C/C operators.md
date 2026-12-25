operators are used to perform operations on variables and values.

C divides operators into groups :
- Arithmetic
- Assignment
- Comparison
- Logical
- Bitwise
## Operator precedence
|Category|Operator|Associativity|
|---|---|---|
|Postfix|() [] -> . ++ - -|Left to right|
|Unary|+ - ! ~ ++ - - (type)* & sizeof|Right to left|
|Multiplicative|* / %|Left to right|
|Additive|+ -|Left to right|
|Shift|<< >>|Left to right|
|Relational|< <= > >=|Left to right|
|Equality|== !=|Left to right|
|Bitwise AND|&|Left to right|
|Bitwise XOR|^|Left to right|
|Bitwise OR|\||Left to right|
|Logical AND|&&|Left to right|
|Logical OR|\|\||Left to right|
|Conditional|?:|Right to left|
|Assignment|= += -= *= /= %=>>= <<= &= ^= \|=|Right to left|
|Comma|,|Left to right|

## Arithmetic

| Operator | Name           | Description                            | Example |
| -------- | -------------- | -------------------------------------- | ------- |
| +        | Addition       | Adds together two values               | x + y   |
| -        | Subtraction    | Subtracts one value from another       | x - y   |
| *        | Multiplication | Multiplies two values                  | x * y   |
| /        | Division       | Divides one value by another           | x / y   |
| %        | Modulus        | Returns the division remainder         | x % y   |
| ++       | Increment      | Increases the value of a variable by 1 | ++x     |
| --       | Decrement      | Decreases the value of a variable by 1 | --x     |
### Incrementing and Decrementing
The `++` operator increases a value by 1, while the `--` operator decreases a value by 1:
```
int x = 5;

++x; // Increment x by 1
printf("%d\n", x); // 6

--x; // Decrement x by 1
printf("%d\n", x); // 5
```

using the ++ as a prefix or suffix can change how the code behaves for example `printf("%d", x++)` will print the value of x then increment it the opposite is true `printf("%d", ++x)` this will increment then print the incremented x. 

this is also the case in assignment `z = x++` is not equal to `z = ++x`.

```
#include <stdio.h>

int main(){
	int x  = 5, y = 5, z;
	z = x++ + ++y;
	// z = 5 + 6 then x = x + 1
	
	printf("x: %d y: %d z: %d\n", x, y, z);
	
	return 0;
}

x: 6 y:6 z: 11
```

## Assignment

| Operator | Example | Same As    |
| -------- | ------- | ---------- |
| =        | x = 5   | x = 5      |
| +=       | x += 3  | x = x + 3  |
| -=       | x -= 3  | x = x - 3  |
| *=       | x *= 3  | x = x * 3  |
| /=       | x /= 3  | x = x / 3  |
| %=       | x %= 3  | x = x % 3  |
| &=       | x &= 3  | x = x & 3  |
| \|=      | x \|= 3 | x = x \| 3 |
| ^=       | x ^= 3  | x = x ^ 3  |
| >>=      | x >>= 3 | x = x >> 3 |
| <<=      | x <<= 3 | x = x << 3 |

## Comparison

| Operator | Name                     | Example | Description                                                                 |
| -------- | ------------------------ | ------- | --------------------------------------------------------------------------- |
| ==       | Equal to                 | x == y  | Returns 1 if the values are equal                                           |
| !=       | Not equal                | x != y  | Returns 1 if the values are not equal                                       |
| >        | Greater than             | x > y   | Returns 1 if the first value is greater than the second value               |
| <        | Less than                | x < y   | Returns 1 if the first value is less than the second value                  |
| >=       | Greater than or equal to | x >= y  | Returns 1 if the first value is greater than, or equal to, the second value |
| <=       | Less than or equal to    | x <= y  | Returns 1 if the first value is less than, or equal to, the second value    |

The return value of a comparison is either `1` or `0`, which means **true** (`1`) or **false** (`0`).

```
int age = 18;

printf("%d\n", age >= 18); // 1 (true), old enough to vote
printf("%d\n", age < 18);  // 0 (false), not old enough
```

## Logical

Logical operators are used to determine the logic between variables or values, by combining multiple conditions.

| Operator | Name | Example            | Description                                      |
| -------- | ---- | ------------------ | ------------------------------------------------ |
| &&       | AND  | x < 5 &&  x < 10   | Returns 1 if both statements are true            |
| \|\| | OR   | x < 5 \|\| x < 4     | Returns 1 if one of the statements is true       |
| !        | NOT  | !(x < 5 && x < 10) | Reverse the result, returns 0 if the result is 1 |
### example
```c
bool isLoggedIn = true;
bool isAdmin = false;

printf("Regular user: %s\n", (isLoggedIn && !isAdmin) ? "true" : "false");
printf("Has access: %s\n", (isLoggedIn || isAdmin) ? "true" : "false");
printf("Not logged in: %s\n", (!isLoggedIn) ? "true" : "false");

Regular user: true  
Has access: true  
Not logged in: false
```

it print after checking conditions the `?` is a ternary operator which is like a short `if-else`.

## Bitwise

With A = 60 (0011 1100) and B = 13 (0000 1101):

|Operator|Description|Example|
|---|---|---|
|&|Binary AND Operator copies a bit to the result if it exists in both operands.|(A & B) = 12, i.e., 0000 1100|
|\||Binary OR Operator copies a bit if it exists in either operand.|(A \| B) = 61, i.e., 0011 1101|
|^|Binary XOR Operator copies the bit if it is set in one operand but not both.|(A ^ B) = 49, i.e., 0011 0001|
|~|Binary One's Complement Operator is unary and has the effect of 'flipping' bits.|(~A ) = ~(60) = -61, i.e., 1100 0011 (two's complement)|
|<<|Binary Left Shift Operator. The left operands value is moved left by the number of bits specified by the right operand.|A << 2 = 240 i.e., 1111 0000|
|>>|Binary Right Shift Operator. The left operands value is moved right by the number of bits specified by the right operand.|A >> 2 = 15 i.e., 0000 1111|

## Other operators

| Operator | Description                                      | Example                                           |
| -------- | ------------------------------------------------ | ------------------------------------------------- |
| sizeof() | Returns the size of a variable.                  | sizeof(a), where a is integer, will return 4.     |
| &        | Returns the address of a variable.               | &a; returns the actual address of the variable.   |
| *        | Value at the address stored in a pointer.                           | *a;                                               |
| ?:       | Conditional Expression.                          | If Condition is true ? then value X, else value Y |
| .        | Member access operator                           | var.member                                        |
| −>       | Access members of a struct variable with pointer | ptr −> member;                                    |
### The `.` operator
The dot operator is a **member selection operator,** when used with the struct or union variable. The dot (.) operator has the **highest operator precedence in C** Language and its associativity is from left to right.

```
var.member;
```

Here, var is a variable of a certain struct or a union type, and member is one of the elements defined while creating structure or union.

```
#include <stdio.h> 

struct book{ 
	char title[10]; 
	double price; int pages; 
}; 

int main(){ 
	struct book b1 = {"Learn C", 675.50, 325}; 
	printf("Title: %s\n", b1.title); 
	printf("Price: %lf\n", b1.price); 
	printf("No of Pages: %d\n", b1.pages); 
	printf("size of book struct: %d", sizeof(struct book)); 
	
	return 0; 
}

Title: Learn C
Price: 675.500000
No of Pages: 325
size of book struct: 32
```
