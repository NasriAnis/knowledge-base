## Types
- Integers - whole numbers which can be either positive or negative. Defined using `char`, `int`, `short`, `long` or `long long`.

- Unsigned integers - whole numbers which can only be positive. Defined using `unsigned char`, `unsigned int`, `unsigned short`, `unsigned long` or `unsigned long long`.

- Floating point numbers - real numbers (numbers with fractions). Defined using `float` and `double`.

- Structures - will be explained later, in the Structures section.

Note : before C99, C did not have a Boolean type (now use `bool` from `<stdbool.h>`); old code defined it using :
```
#define BOOL char
#define FALSE 0
#define TRUE 1
```
## Declaring a variable
Syntax :
```
type variableName = value ;
```
or :
```
// Declare a variable  
int myNum;  
  
// Assign a value to the variable  
myNum = 15;
```
##### Declare multiple variable
```
int x = 5, y = 6, z = 50;  
printf("%d", x + y + z);
```
##### Print multiple variable
```
printf("%d %d %d", x, y, z);
```

## Variables and memory

when a variable is initialized space is reserved for the variable in memory that even if no value have been assigned to the variable, the space is equivalent to the data type.

however there is ways to delay memory usage and that by :
### using a pointer and allocate memory after
for example :
```
int *p = NULL;  // does not allocate space for an int
p = malloc(sizeof(int)); 
*p = 10;
```
### use arrays allocated later
```
int *arr = NULL;   // no array memory yet
arr = malloc(100 * sizeof(int));   // now memory exists
```
### Use struct pointer
```
struct Data *d = NULL;  // no memory yet
d = malloc(sizeof(struct Data));  // now memory is allocated
```

## Lvalue and rvalue

an lvalue is something that lives in memory and has an identifiable location, where as rvalue doesn't have an address its a temporary value that does not live in memory in a way you can access.

## Examples

```
// Create variables of different data types  
int items = 50;  
float cost_per_item = 9.99;  
float total_cost = items * cost_per_item;  
char currency = '$';  
  
// Print variables  
printf("Number of items: %d\n", items);  
printf("Cost per item: %.2f %c\n", cost_per_item, currency);  
printf("Total cost = %.2f %c\n", total_cost, currency);
```

### boolean

with if statement :
```
int myAge = 25;  
int votingAge = 18;  
  
if (myAge >= votingAge) {  
  printf("Old enough to vote!");  
} else {  
  printf("Not old enough to vote.");  
}
```
