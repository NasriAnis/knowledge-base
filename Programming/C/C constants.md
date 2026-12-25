## const

With the `const` keyword a variable can be made unchangeable once declared.

```
const type NAME = val;
```

A good practice is to declare a const variable with upper case.

```
const float PI; 
PI = 3.14159265359;

error: assignment of read-only variable 'PI'
```
this cant be done,  you must initialize the constant value at the time of the declaration. this is because a `const` variable can never be assigned after its declaration, so if you don't initialize it you are stuck with its default value (garbage for a local, 0 for a global).

## #define

using the `#define` preprocessor directive is an effective way to define a constant.

```
#define NAME value
// no '=' and no ';' : the preprocessor pastes everything after NAME, so
// #define PI = 3.14 would turn `x = PI;` into `x = = 3.14;`
```

## const vs #define

the `#define` is a preprocessor macro, this happens before the compiler sees the code. the preprocessor literally replaces the text with the value you assigned with everywhere in the code like a copy paste. in addition it has no type because the compiler doesn't sees it as a variable so no memory allocation, no type checking and faster.

the const in the other hand creates a real variable stored in memory

| Feature              | `#define`          | `const`                                     |
| -------------------- | ------------------ | ------------------------------------------- |
| Type?                | ❌ None (text only) | ✔ Has a type (`int`, `float`, etc.)         |
| Allocates memory?    | ❌ No               | ✔ Yes                                       |
| Visible to debugger? | ❌ No               | ✔ Yes                                       |
| Checked by compiler? | ❌ No               | ✔ Yes                                       |
| Scope?               | Global everywhere  | Block/local/global depending on declaration |
| Can be modified?     | Not applicable     | Read-only (compiler-enforced)               |
| Safe?                | ❌ Many pitfalls    | ✔ Much safer                                |
### Use `#define` for:
- Header guards
- Conditional compilation
- Simple numeric constants for old C90 code
- Macros that must be expanded at compile time only
### Use `const` for:
- Any value that has a type
- Safer constants
- Local constants inside functions
- Variables that should be read-only
- Anything involving pointers

## const with pointers

despite using const to make constant variable, const can be used in different context :
### pointer to constant
this points to a constant value which cannot be modified however the pointer itself can change because its a variable and it can point somewhere else

```
const type* name;
// or
type const* name;
```

A "pointer to a constant" means the pointer can point to different variables, but the value of the object being pointed to cannot be changed through this pointer.

example pointer to constant with an integer :
```
#include <stdio.h>

int main (){
    int x = 30;
    int z = 10;

    const int* y = &x;

    //*y = 20; // this is not possible
    y = &z; // this is possible

    printf("%i", *y); //returns 10

    // the * means the value of where the variable points to

    // for example *y means the value where y points

    // here y points to the address of z &z

}
```

example pointer to constant with an array :
```
#include <stdio.h> 

int main() { 
	int arr[] = {1, 2, 3}; 
	
	// Pointer to constant integer (array base address) 
	const int *ptr = arr; //we dont use & here because an array name is a pointer to the first element
	printf("First element: %d\n", *ptr); //1
	
	// *ptr = 5; // not allowed (cannot change array element via ptr) 
	ptr++; // Allowed (can move pointer to next element) 
	printf("Second element: %d\n", *ptr); //2
return 0; 
}
```
### Const pointer to variable
this means the pointer itself is a constant variable, thus we cannot alter the pointer to point to another variable.

```
int* const ptr;
```

example :
```
#include <stdio.h>

int main (){
    int x = 30;
    int z = 10;

    int* const y = &x;

    *y = 20; // this is possible
    //y = &z; // // pointer cannot point to another variable

    printf("%i", *y); //returns 20

      // the * means the value of where the variable points to

    // for example *y means the value where y points

    // here y points to the address of x &x
}
```
this example is the opposite of the example above.
### constant pointer to constant 
this is a combination of the two above, which means we cannot alter the value pointed to by the pointer, also the pointer cannot point to other variables.

```
const int* const ptr;
```

example:
```
#include <stdio.h>

int main (){
    int x = 30;
    int z = 10;

    const int* const y = &x;

    //*y = 20; // this is not possible
    //y = &z; // this is not possible

    printf("%i", *y); //returns 30

    // the * means the value of where the variable points to
    // for example *y means the value where y points
    // here y points to the address of x &x
}
```

## Changing a constant (undefined behavior)

note: modifying a `const` object through a pointer is **undefined behavior** in C. The output below is what one compiler happened to print; with optimizations the compiler may keep using 10, or the program may crash if `x` is in read-only memory.

By definition a constant cant be changed however there is a way to change a const variable and that using a pointer variable. A Pointer is a variable that stores the address of another variable. Since it is a variable, its value can be changed. Moreover, this change reflects in the original variable.

```
#include <stdio.h> 
int main(){
 
const int x = 10; 
printf("Initial Value of Constant: %d\n", x);

// y is a pointer to constant x 
int* y = &x; 

// assign new value 
*y = 100; 

printf("Value of Constant after change: %d", x); 

return 0; 
}

Initial Value of Constant: 10
Value of Constant after change: 100
```

Note that this technique is effective only for those **constants** which are defined using the **const** qualifier.

If you have defined your constant using the **#define** directive, then you cannot apply this process. This is because the pointer has a data type, and it must be of the same type whose address is to be stored. On the other hand, the constant defined using the **#define** directive doesn't really have a data type. It is in fact a macro whose value is substituted by the preprocessor before compilation.
