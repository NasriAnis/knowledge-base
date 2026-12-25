Arrays are used to store multiple values instead of declaring separate variables for each value, to create an array we define first the data type and specify the name of the array followed by square brackets.
```
int myNumbers[] = {25, 50, 75, 100};
```

## Access element 
To access element of an array we refer to its index number.
```
int myNumbers[] = {25, 50, 75, 100};  
printf("%d", myNumbers[0]);  
  
// Outputs 25
```
## Change array element
To change a specific element we refer to its index.
```
myNumbers[0] = 33;
```
## Set array size
```
// Declare an array of four integers:  
int myNumbers[4];  
  
// Add elements  
myNumbers[0] = 25;  
myNumbers[1] = 50;  
myNumbers[2] = 75;  
myNumbers[3] = 100;
```


Element inside arrays must be the same data type!

## Array size

### Get size
To get the size of an array in bytes we use the `sizeof` operator.
```c
int myNumbers[] = {10, 25, 50, 75, 100};

printf("%zu", sizeof(myNumbers));  // Prints 20
```
### Get number of elements
Using this formula :
```c
int myNumbers[] = {10, 25, 50, 75, 100};
int length = sizeof(myNumbers) / sizeof(myNumbers[0]);

printf("%d", length);  // Prints 5
```

## Loop through an array

```
#include <stdio.h>
int main(){

    int myarray[] = {1, 2, 3, 4};
    int i;

    for (i=0; i < sizeof(myarray) / sizeof(myarray[0]); i++) {
        printf("%d\n", myarray[i]);
    }
    return 0;

}
```

## Multidimensional arrays

A multidimensional array is basically an array of array.
### 2D arrays

```
int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };  
```

The first dimension represents the number of rows **[2]**, while the second dimension represents the number of columns **[3]**. The values are placed in row-order, and can be visualized like this:

![](https://www.w3schools.com/c/col-row.png)

##### Access
```
int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };  
  
printf("%d", matrix[0][2]);  // Outputs 2
```
##### Make modifications
```
int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };  
matrix[0][0] = 9;  
  
printf("%d", matrix[0][0]);  // Now outputs 9 instead of 1
```
##### Loop into a 2D array
```
int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };  
  
int i, j;  
for (i = 0; i < 2; i++) {  
  for (j = 0; j < 3; j++) {  
    printf("%d\n", matrix[i][j]);  
  }  
}
```


We can also make as much dimensions with arrays like 4D...
