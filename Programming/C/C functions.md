## Create a function
Outside the main function we declare our function name followed by parenthesis `()` and we write the code to execute when we call the function inside `{}`.

```
void myFunction() {  
  // code to be executed  
}
```

## Parameters and return values

Information can be passed to functions as a parameter. Parameters act as variables inside the function.

Parameters are specified after the function name, inside the parentheses. You can add as many parameters as you want, just separate them with a comma:
```
returnType functionName(parameter1, parameter2, parameter3) {  
  // code to be executed  
}
```
### Return values
The `void` keyword, used in the previous examples, indicates that the function should not return a value. If you want the function to return a value, you can use a data type (such as `int` or `float`, etc.) instead of `void`, and use the `return` keyword inside the function:
```
int myFunction(int x) {  
  return 5 + x;  
}  
  
int main() {  
  printf("Result is: %d", myFunction(3));  
  return 0;  
}  
  
// Outputs 8 (5 + 3)
```

```
int myFunction(int x, int y) {  
  return x + y;  
}  
  
int main() {  
  printf("Result is: %d", myFunction(5, 3));  
  return 0;  
}  
  
// Outputs 8 (5 + 3)
```

**Tip:** If you have many "result variables", it is better to store the results in an array:

```
int calculateSum(int x, int y) {  
  return x + y;  
}  
  
int main() {  
  // Create an array  
  int resultArr[6];  
  
  // Call the function with different arguments and store the results in the array  
  resultArr[0] = calculateSum(5, 3);  
  resultArr[1] = calculateSum(8, 2);  
  resultArr[2] = calculateSum(15, 15);  
  resultArr[3] = calculateSum(9, 1);  
  resultArr[4] = calculateSum(7, 7);  
  resultArr[5] = calculateSum(1, 1);  
  
  for (int i = 0; i < 6; i++) {  
    printf("Result%d is = %d\n", i + 1, resultArr[i]);  
  }  
  
  return 0;  
}
```

## Variable scope

In C, variables are only accessible inside the region they are created. This is called **scope**.
### Local scope
A variable created inside a function belongs to the _local scope_ of that function, and can only be used inside that function.
### Global scope
A variable created outside of a function, is called a **global variable** and belongs to the _global scope_.
##### Naming variables
If you operate with the same variable name inside and outside of a function, C will treat them as two separate variables; One available in the global scope (outside the function) and one available in the local scope (inside the function):
```
// Global variable x  
int x = 5;  
  
void myFunction() {  
  // Local variable with the same name as the global variable (x)  
  int x = 22;  
  printf("%d\n", x); // Refers to the local variable x  
}  
  
int main() {  
  myFunction();  
  
  printf("%d\n", x); // Refers to the global variable x  
  return 0;  
}
```

## Declaration and definition

To keep code organized, it is common to separate the declaration and the definition of the function.

You will often see C programs that have function declaration above `main()`, and function definition below `main()`.

```
// Function declaration  
void myFunction();  
  
// The main method  
int main() {  
  myFunction();  // call the function  
  return 0;  
}  
  
// Function definition  
void myFunction() {  
  printf("I just got executed!");  
}
```
### What about parameters
```
// Function declaration  
int myFunction(int x, int y);  
  
// The main method  
int main() {  
  int result = myFunction(5, 3); // call the function  
  printf("Result is = %d", result);  
  return 0;  
}  
  
// Function definition  
int myFunction(int x, int y) {  
  return x + y;  
}
```
### Function calling other functions
As long as you declare functions first, it is also possible to use functions to call other functions:
```
// Declare two functions, myFunction and myOtherFunction  
void myFunction();  
void myOtherFunction();  
  
int main() {  
  myFunction(); // call myFunction (from main)  
  return 0;  
}  
  
// Define myFunction  
void myFunction() {  
  printf("Some text in myFunction\n");  
  myOtherFunction(); // call myOtherFunction (from myFunction)  
}  
  
// Define myOtherFunction  
void myOtherFunction() {  
  printf("Hey! Some text in myOtherFunction\n");  
}
```

## Recursion

Recursion is the technique of making a function call itself. This technique provides a way to break complicated problems down into simple problems which are easier to solve.

```c
#include <stdio.h>

int sum(int k);

int main() {
  int result = sum(10);
  printf("%d", result);
  return 0;
}

int sum(int k) {
  if (k > 0) {
    return k + sum(k - 1);
  } else {
    return 0;
  }
}
```

```c
#include <stdio.h>

void countdown(int n);

int main() {
  countdown(5);
  return 0;
}

void countdown(int n) {
  if (n > 0) {
    printf("%d ", n);
    countdown(n - 1);
  }
}
```
