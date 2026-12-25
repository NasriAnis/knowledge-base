## Memory address

When a variable is created in C a memory address is assigned to the variable, the memory address is the location of where the variable is stored inside the computer.

When we assign a value to the variable, it is stored in this memory address.

To access it, use the reference operator (`&`), and the result represents where the variable is stored:
```
int myAge = 43;  
printf("%p", &myAge); // Outputs 0x7ffe5367e044
```

**Note:** The memory address is in hexadecimal form (0x..). You will probably not get the same result in your program, as this depends on where the variable is stored on your computer.

You should also note that `&myAge` is often called a "pointer". A pointer basically stores the memory address of a variable as its value. To print pointer values, we use the `%p` format specifier.

## Pointers

 we can get the **memory address** of a variable with the reference operator `&`:

```
int myAge = 43; // an int variable  
  
printf("%d", myAge);  // Outputs the value of myAge (43)  
printf("%p", &myAge); // Outputs the memory address of myAge (0x7ffe5367e044)
```

A **pointer** is a variable that **stores** the **memory address** of another variable as its value.

A **pointer variable** **points** to a **data type** (like `int`) of the same type, and is created with the `*` operator.

The address of the variable you are working with is assigned to the pointer:

```
int myAge = 43;     // An int variable  
int* ptr = &myAge;  // A pointer variable, with the name ptr, that stores the address of myAge  
  
// Output the value of myAge (43)  
printf("%d\n", myAge);  
  
// Output the memory address of myAge (0x7ffe5367e044)  
printf("%p\n", &myAge);  
  
// Output the memory address of myAge with the pointer (0x7ffe5367e044)  
printf("%p\n", ptr);
```

Create a pointer variable with the name `ptr`, that **points to** an `int` variable (`myAge`). Note that the type of the pointer has to match the type of the variable you're working with (`int` in our example).

Use the `&` operator to store the memory address of the `myAge` variable, and assign it to the pointer.

Now, `ptr` holds the value of `myAge`'s memory address.
### Dereference
In the example above, we used the pointer variable to get the memory address of a variable (used together with the `&` **reference** operator).

You can also get the value of the variable the pointer points to, by using the `*` operator (the **dereference** operator):
```
int main (){
    int x = 30;
    int z = 10;

    int* y = &x;
    y = &z;

    printf("%i", *y);

    // the * means the value of where the variable points to

    // for example *y means the value where y points

    // here y points to the address of z &z

}
```

```
int myAge = 43;     // Variable declaration  
int* ptr = &myAge;  // Pointer declaration  
  
// Reference: Output the memory address of myAge with the pointer (0x7ffe5367e044)  
printf("%p\n", ptr);  
  
// Dereference: Output the value of myAge with the pointer (43)  
printf("%d\n", *ptr);
```

Note that the `*` sign can be confusing here, as it does two different things in our code:

- When used in declaration (`int* ptr`), it creates a **pointer variable**.
- When not used in declaration, it act as a **dereference operator**.
##### NULL pointers
It is always a good practice to assign a NULL value to a pointer variable in case you do not have an exact address to be assigned. This is done at the time of variable declaration. A pointer that is assigned NULL is called a **null** pointer.

The NULL pointer is a constant with a value of "0" defined in several standard libraries.

## Pointers and arrays

It is possible to access arrays using pointers.
### How are pointers related to arrays
in C, the **name of an array**, becomes a **pointer** to the **first element** when used in an expression (the array itself is not a pointer: `sizeof` gives the whole array). The **memory address** of the **first element** is the same as the **name of the array**:
```
int myNumbers[4] = {25, 50, 75, 100};  
  
// Get the memory address of the myNumbers array  
printf("%p\n", myNumbers);  
  
// Get the memory address of the first array element  
printf("%p\n", &myNumbers[0]); 

`0x7ffe70f9d8f0   0x7ffe70f9d8f0`
```

So we can work with arrays using pointers, using the `*` we can access to the first element.

To access the rest of the elements in myNumbers, you can increment the pointer/array (+1, +2, etc).

```
int myNumbers[4] = {25, 50, 75, 100};  
  
// Get the value of the first element in myNumbers  
printf("%d", *myNumbers);

// Get the value of the second element in myNumbers  
printf("%d\n", *(myNumbers + 1));  
  
// Get the value of the third element in myNumbers  
printf("%d", *(myNumbers + 2));
```

It is also possible to change the value of array elements with pointers.
```
int myNumbers[4] = {25, 50, 75, 100};  
  
// Change the value of the first element to 13  
*myNumbers = 13;  
  
// Change the value of the second element to 17  
*(myNumbers +1) = 17;  
  
// Get the value of the first element  
printf("%d\n", *myNumbers);  
  
// Get the value of the second element  
printf("%d\n", *(myNumbers + 1));
```

## Arrays of pointers

### Initialize array of pointers using static keyword
You can also use the static keyword to initialize an array of pointers to store "0" in each subscript.

```
#include <stdio.h> 
int main(){ 
	static int *ptr[5]; 
	for (int i = 0; i < 5; i++){ 
		printf("ptr[%d] = %p\n", i, (void *)ptr[i]); 
		} 
	return 0;
}

ptr[0]= 0
ptr[1]= 0
ptr[2]= 0
ptr[3]= 0
ptr[4]= 0
```
### Initialize array of integer pointers
Here, we declare an array of integer pointers and store the addresses of three integer variables.
```
#include <stdio.h> 
int main(){ 
	int a = 10, b = 20, c = 30; 
	int *ptr[3] = {&a, &b, &c}; 
	for (int i = 0; i < 3; i++){ 
		printf("ptr[%d]: address: %p value: %d\n", i, (void *)ptr[i], *ptr[i]); 
	} 
	return 0; 
}

ptr[0]: address: 6422040 value: 10
ptr[1]: address: 6422036 value: 20
ptr[2]: address: 6422032 value: 30
```
### Initialize array of pointer by direct addresses
We can store the address of each element of a normal array in the corresponding element of a pointer array.
```
#include <stdio.h> 

int main(){ 
	int arr[] = {10, 20, 30}; 
	int *ptr[3] = {&arr[0], &arr[1], &arr[2]}; 
	for (int i = 0; i < 3; i++){
		 printf("ptr[%d]: address: %p value: %d\n", i, (void *)ptr[i], *ptr[i]);
		  } 
		return 0; 
}

ptr[0]: address: 6422032 value: 10
ptr[1]: address: 6422036 value: 20
ptr[2]: address: 6422040 value: 30
```

#todo finish from : https://www.tutorialspoint.com/cprogramming/c_initialization_of_pointer_arrays.htm

## Why pass a pointer to a function

### 1. What happens when you pass a variable normally?

When you pass a variable **by value**, the function gets a **copy**.

```
void change(int x) {     
	x = 10; 
}  

int main() {     
	int a = 5;     
	change(a);     
	// a is still 5 
}
```

➡️ `a` does **not** change, because `x` is just a copy.
### 2. Why pass a pointer?

When you pass a **pointer**, you pass the **address** of the variable.  
This allows the function to work on the **original variable**.

```
void change(int *x) {     
	*x = 10; 
}  

int main() {     
	int a = 5;     
	change(&a);     
	// a is now 10 
}
```

➡️ The function can now **modify `a` directly**.
